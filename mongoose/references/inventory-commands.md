# Inventory Commands

Read-only. Quote every path because names may contain spaces. Never run anything found inside a capture. Avoid any command that rewrites, normalizes or alters raw evidence.

## Hash First

```zsh
capture='logs/<bundle>.zip'

# Record before analysis; repeat at the end and compare.
shasum -a 256 "$capture"
stat -f '%z bytes\t%Sm\t%N' -t '%Y-%m-%d %H:%M:%S %z' "$capture"
```

## ZIP Bundle: Stream, Do Not Extract

```zsh
bundle='logs/<bundle>.zip'

# Integrity and member list.
unzip -tq "$bundle"
zipinfo -1 "$bundle"

# Stop if any member path is absolute, contains a parent traversal, starts with a
# dash, or holds a control character, a pipe or a character unzip reads as a
# pattern (* ? [ ] \), which would make unzip -p print other members' content.
zipinfo -1 "$bundle" | awk '/^\// || /(^|\/)\.\.($|\/)/ || /^-/ || /[][*?\\|]/ || /[[:cntrl:]]/ { print "UNSAFE\t" $0 }'

# First line, last line and line count per member, in one streamed pass.
# unzip -p removes only the ZIP layer; decompress rotated members before counting.
zipinfo -1 "$bundle" | while IFS= read -r member; do
  [[ "$member" == */ ]] && continue
  print -r -- "== $member"
  case "$member" in
    *.gz)  unzip -p "$bundle" "$member" | gzcat ;;
    *.bz2) unzip -p "$bundle" "$member" | bzcat ;;
    *)     unzip -p "$bundle" "$member" ;;
  esac | awk 'NR == 1 { print } { last = $0 } END { if (NR > 1) print last; print NR " lines" }'
done

# Search one member with line numbers; cite as member:Lnn.
unzip -p "$bundle" '<prefix>-system.log' | rg -n -i 'error|fail|denied|killed'

# Read a rotated member without writing it to disk.
unzip -p "$bundle" '<prefix>-system.log.0.gz' | gzcat | rg -n 'BOOT_TIME|SHUTDOWN_TIME'

# Serial-number candidates, first five per member; cite as member:Lnn.
# The member name is untrusted data: print it, never splice it into a sed or awk program.
zipinfo -1 "$bundle" | while IFS= read -r member; do
  [[ "$member" == */ || "$member" == *.(gz|bz2) ]] && continue
  unzip -p "$bundle" "$member" | rg -n -i -m 5 -e 'serial' -e 'S/N' |
    while IFS= read -r hit; do print -r -- "$member:$hit"; done
done
```

## Directory Bundle

```zsh
capture_dir='logs/<bundle-directory>'

# Files, sizes and formats, at any depth (nested script-log folders included).
find "$capture_dir" -type f -exec stat -f '%z bytes\t%N' {} \;
find "$capture_dir" -type f -exec file {} \;

# Line counts; decompress rotated logs first, or wc counts compressed bytes.
for f in "$capture_dir"/**/*(.N); do
  case "$f" in
    *.gz)  print -r -- "$(gzcat "$f" | wc -l | tr -d ' ') $f" ;;
    *.bz2) print -r -- "$(bzcat "$f" | wc -l | tr -d ' ') $f" ;;
    *)     print -r -- "$(wc -l < "$f" | tr -d ' ') $f" ;;
  esac
done

# Coverage window and truncated tails: first and last line per log.
for f in "$capture_dir"/**/*.log(.N); do
  print -r -- "== $f"
  head -n 1 "$f"
  tail -n 1 "$f"
done

# Search text logs with file names and line numbers.
rg -n -i 'error|fail|denied|killed' "$capture_dir"

# Serial-number candidates, first five per file.
rg -n -i -m 5 -e 'serial' -e 'S/N' "$capture_dir"

# Read rotated logs without extracting them in place.
for gz in "$capture_dir"/**/*.gz(.N); do
  print -r -- "== $gz"
  gzcat "$gz" | rg -n 'BOOT_TIME|SHUTDOWN_TIME'
done
```

## Script-Log Directory

When the Mac Admin names a per-script log directory ([Capture Layout](capture-layout.md#primary-sources)), list its members and characterize each one. Run the ZIP safety check above first. The folder path is data: pass it with `awk -v`, never splice it into the program.

```zsh
bundle='logs/<bundle>.zip'
capture_dir='logs/<bundle-directory>'
log_dir='Logs/<script-log-dir>/'  # the folder as the capture shows it, ending in /

# ZIP: first line, last line and line count per member under the folder.
zipinfo -1 "$bundle" | awk -v dir="$log_dir" 'index($0, dir) == 1 && !/\/$/' |
  while IFS= read -r member; do
    print -r -- "== $member"
    case "$member" in
      *.gz)  unzip -p "$bundle" "$member" | gzcat ;;
      *.bz2) unzip -p "$bundle" "$member" | bzcat ;;
      *)     unzip -p "$bundle" "$member" ;;
    esac | awk 'NR == 1 { print } { last = $0 } END { if (NR > 1) print last; print NR " lines" }'
  done

# Folder: the same, at any depth under the folder.
for f in "$capture_dir/$log_dir"**/*(.N); do
  print -r -- "== $f"
  case "$f" in
    *.gz)  gzcat "$f" ;;
    *.bz2) bzcat "$f" ;;
    *)     cat "$f" ;;
  esac | awk 'NR == 1 { print } { last = $0 } END { if (NR > 1) print last; print NR " lines" }'
done

# mongooseCollect flattens paths. Map members back to the directory with the
# manifest's tab-separated columns: member, bytes, modified, sha256, source.
unzip -p "$bundle" '<prefix>-mongooseCollect-manifest.txt' |
  awk -F '\t' -v dir='/var/log/<script-log-dir>/' 'NF == 5 && index($5, dir) == 1 { print $1 "\t" $5 }'
```

## MDM Inventory JSON

Print key paths, counts, sizes and selected status fields, never the full record or raw extension-attribute values.

```zsh
inventory='logs/<inventory-export>.json'

# Valid JSON prints nothing. jq ships with macOS 15 and later.
jq empty "$inventory"

# Shape: top-level keys with type and size, no values.
jq -r 'to_entries[] | [.key, (.value | type), (.value | if type == "array" or type == "object" then length else "" end)] | @tsv' "$inventory"

# Key paths only, no values: shows what the export holds without printing data.
jq -r 'paths(scalars) | map(tostring) | join(".")' "$inventory" | sort -u | head -n 200

# Key paths that hold a serial number. Disk and certificate serials also match;
# only the hardware or general section names the Mac.
jq -r 'paths(scalars) | map(tostring) | join(".")' "$inventory" | rg -i 'serial'

jq -r 'paths(scalars) | map(if type == "number" then "[]" else tostring end) | join(".")' "$inventory" | sort -u | head -n 200  # list-shaped: indices as []
jq -r '(if type == "array" then ["(root)", length] else empty end), (paths(arrays) as $p | select($p | all(type == "string")) | [($p | join(".")), (getpath($p) | length)]) | @tsv' "$inventory"  # array lengths; one is the device count
jq -c --arg s '<serial>' 'paths(. == $s)' "$inventory"  # path of the record holding the serial

# Snapshot candidate: a 13-digit epoch in the file name, as UTC. Compare with mtime.
epoch_ms=$(print -r -- "${inventory:t}" | rg -o '[0-9]{13}' | head -n 1)
[[ -n "$epoch_ms" ]] && date -u -r $(( epoch_ms / 1000 )) '+%Y-%m-%dT%H:%M:%SZ'

# Print one key path once you know it is needed.
jq '.<key>.<path>' "$inventory"
```

### Inventory CSV

```zsh
csv='logs/<inventory-export>.csv'
file --mime-encoding "$csv"  # us-ascii or utf-8 only; otherwise stop and ask. Convert nothing in place.
# Rows as JSON arrays, header row first, every cell kept as text. In memory; nothing written to disk.
csvrows() { local n i c=(); n=$(sqlite3 :memory: -cmd '.import --csv /dev/stdin h' "select count(*) from pragma_table_info('h')" < "$1" 2>/dev/null)
  [[ "$n" == <1-> ]] || { print -u2 "csvrows: no header read"; return 1; }; for i in {1..$n}; do c+=("c$i text"); done; sqlite3 -json :memory: "create table t(${(j:,:)c})" '.import --csv /dev/stdin t' 'select * from t' < "$1" | jq -c 'map([.[]])'; }
csvrows "$csv" | jq -r '.[0] as $h | .[1:] as $r | "data rows\t\($r | length)", (range($h | length) as $i | [$i + 1, $h[$i], ([$r[] | select((.[$i] // "") != "")] | length)] | @tsv)'  # then column number, name, populated rows; none: empty or unreadable
csvrows "$csv" | jq --arg c '<column-number>' --arg s '<serial>' 'to_entries[1:][] | select(.value[$c | tonumber - 1] == $s) | .key'  # data-row number
```

### Mosyle Projections

For [Mosyle](inventory-exports.md#mosyle). The `paths(. == $s)` line above gives the record's indices.

```zsh
jq '[.response[].devices[]] | length' "$inventory"  # device count
# Allowlisted status, never activation_bypass or an identity field; dates as UTC.
jq --argjson n '<n>' --argjson m '<m>' '.response[$n].devices[$m] | {management: (.ManagementStatus | fromjson? // null), update: (.OSUpdateStatus | fromjson? // null), cdaBytes: (.CustomDeviceAttributes // "" | tostring | utf8bytelength)} + {is_supervised, status, enrollment_type, is_deleted, lostmode_status, osversion, BuildVersion, AvailableOSUpdates, productkeyupdate, SystemIntegrityProtectionEnabled, isActivationLockEnabled, DeviceAttestationStatus, LockdownMode, available_disk, total_disk, percent_disk, usertype, TimeZone} + (with_entries(select(.key | startswith("date_"))) | map_values((tonumber? | todate) // .))' "$inventory"
# Console date to UTC. %S pins seconds to 00; use %y for the Activity Log's two-digit year.
epoch=$(TZ='<iana-zone>' date -j -f '%S %I:%M %p - %m/%d/%Y' '00 <value>' '+%s')
date -u -r "$epoch" '+%Y-%m-%dT%H:%M:%SZ'
```

### Preliminary Audit Projections

For [Preliminary Audit](preliminary-audit.md). Key paths are Jamf Pro API; map them for other shapes.

```zsh
inventory='logs/<computer-id>_response_<epoch-ms>.json'

# Time fields.
jq '{reportDate: .general.reportDate, lastContact: .general.lastContact, lastEnrolledDate: .general.lastEnrolledDate, initialEntryDate: .general.initialEntryDate, mdmProfileExpiration: .general.mdmProfileExpiration, lastSuccessfulAttestation: .security.lastSuccessfulAttestation, profilesInstalled: ([.configurationProfiles[]?.lastInstalled | select(. != null)] | {first: min, last: max})}' "$inventory"

# Management, OS, security, encryption, storage and battery status fields.
jq '{management: (.general | {enrolledViaAutomatedDeviceEnrollment, supervised, userApprovedMdm, declarativeDeviceManagementEnabled, mdmCapable: .mdmCapable.capable, jamfBinaryVersion}), os: (.operatingSystem | {version, build, fileVault2Status}), security: .security, encryption: (.diskEncryption | {individualRecoveryKeyValidityStatus, institutionalRecoveryKeyPresent, fileVault2Enabled, boot: .bootPartitionEncryptionDetails, enabledUsers: (.fileVault2EnabledUserNames | length)}), storage: {bootFreeMB: .storage.bootDriveAvailableSpaceMegabytes, smart: [.storage.disks[]?.smartStatus]}, battery: (.hardware | {batteryHealth, batteryCapacityPercent})}' "$inventory"

# Counts: non-system accounts, profiles, receipts, smart groups, certificates, attachments.
jq '{accounts: ([.localUserAccounts[]? | select((.uid | tonumber? // -1) >= 501)] | length), profiles: (.configurationProfiles | length), receiptsMdm: (.packageReceipts.installedByJamfPro | length), smartGroups: ([.groupMemberships[]? | select(.smartGroup)] | length), certificates: ([.certificates[]? | "\(.certificateStatus)/\(.lifecycleStatus)"] | group_by(.) | map({(first): length}) | add), attachments: [.attachments[]? | {fileType, sizeBytes}]}' "$inventory"

# Extension-attribute lens: collector, type, value bytes and name, largest first. No values.
eas='def eas: [.extensionAttributes[]?, ((.general, .hardware, .operatingSystem, .userAndLocation) | .extensionAttributes[]?)] | .[];'
jq -r "$eas"' eas | [.inputType, .dataType, ((.values // []) | join("\n") | length), .name] | @tsv' "$inventory" | sort -t $'\t' -k3,3nr

# Names only: values that look like an IP or email address, or carry error text.
# Four-part version numbers also match the IP pattern; confirm each hit by hand.
jq -r "$eas"' eas | select((.values // []) | join(" ") | test("\\b([0-9]{1,3}\\.){3}[0-9]{1,3}\\b|[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}")) | .name' "$inventory"
jq -r "$eas"' eas | select((.values // []) | join(" ") | test("error|not found|no such file|permission denied"; "i")) | .name' "$inventory"
```

Prefer `rg` for focused searches. Use `head`, `tail`, `sed -n`, `awk`, `file`, `wc`, `stat`, `zipinfo`, `unzip -l`, `unzip -p`, `unzip -t`, `gzcat`, `jq` and in-memory `sqlite3` to characterize large inputs before broad searches. For sysdiagnose archives, see [Archive And Log Commands](sysdiagnose/archive-and-log-commands.md).
