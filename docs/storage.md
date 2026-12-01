# InfiniScribe storage integration

InfiniScribe uses libinfiniselect for file selection, source resolution,
Android URI grants, and user-chosen save destinations. App code must not launch
SAF pickers or implement another storage picker directly; libinfiniselect may
use SAF internally when Infinifolder is unavailable. The library preserves
authoritative resource identity separately from the current content URI.

When installed, Infinifolder supplies the optional picker and storage
provider for its remote, archive, and filesystem-image sources. Infinifolder
owns those backends, credentials, and private data. InfiniScribe does not include
Folder's storage engine or require the Infinifolder app to launch or build.
Without Folder, libinfiniselect provides local-file selection and its SAF
fallback.

Viewers may stage a document when a parser requires a seekable or complete local
source. Staging remains owned by InfiniScribe, uses its app-private cache and
leases, and does not change the authoritative source URI. For generated copies,
use libinfiniselect's createDocument and SaveRequest/InfiniSelect.saveAs flow.
Use libinfiniselect's shared unsaved-change choices for Save, Save As, Discard,
and Cancel. Save goes through `InfiniSelect.save` with the active storage provider,
revision check, and recovery; Save As calls the library destination picker. When
the source reports a revision conflict, the shared save-failure choices can offer
an explicit overwrite retry or Save As.
Provider grants, remote access, rendering, and write-back behavior need device
acceptance in addition to compilation and JVM tests.
