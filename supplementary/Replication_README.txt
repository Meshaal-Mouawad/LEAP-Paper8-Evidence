Historical verification of RFC corrections — replication materials for COLA R2

The retained Paper8_COLA_R1_Replication_Addendum.zip is the complete offline scientific artifact. R2 reuses the exact earlier experiments and their independent cross-check. The filename identifies the computation version. Unzip the archive and follow its README.md using Python 3.11 or later and its standard library. TP counts correctly included identifiers, FP counts additions, and FN counts omissions relative to the earlier Verified set.

The publicly retrievable W9 input has a pinned link in the paper. The accompanying addendum also contains that input, both reconstruction scripts, stored results and instructions. The public availability of this full addendum has not been established.

On macOS, the optional original baseline verifier resolves archived filenames against the physical temporary-directory path. From the extracted addendum directory, use this command to replay it when the system supplies /var as a symbolic link to /private/var:

( export TMPDIR="$(cd "${TMPDIR:-/tmp}" && pwd -P)"; python3 -I -B baseline/verify.py )

If baseline/ is not yet extracted, follow the baseline-unpacking command in the addendum README first. The two COLA analysis commands do not require this workaround.
