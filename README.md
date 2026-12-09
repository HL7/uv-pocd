# Point-of-Care Device (PoCD) Implementation Guide Repository

This implementation guide focuses on the application of FHIR to the general category of Point-of-Care Devices (PoCD), such as those typically found in a hospital care setting (e.g., physiological monitors, infusion pumps, ventilators, pulse-oximeters, etc.).

### Canonical URL
The canonical URL of this implementation guide is http://hl7.org/fhir/uv/pocd

### Continuous Integration Build
The rendered implementation guide is available at https://build.fhir.org/ig/HL7/uv-pocd

For the build log, see https://build.fhir.org/ig/HL7/uv-pocd/build.log  
For validation output, see https://build.fhir.org/ig/HL7/uv-pocd/qa.html

### Local Build
Install Java, [SUSHI](https://fshschool.org/docs/sushi/installation/), and
[Jekyll](https://jekyllrb.com/docs/installation/). Clone this repository and run
the commands below from the `uv-pocd` directory. The Publisher invokes SUSHI
and Jekyll as part of the build.

#### Install or update the Publisher

On macOS or Linux, download the latest Publisher to a shared directory outside
the repository. Run the same command again to update it:

```sh
mkdir -p "$HOME/.fhir/tools/publisher"
curl -fL https://github.com/HL7/fhir-ig-publisher/releases/latest/download/publisher.jar \
  -o "$HOME/.fhir/tools/publisher/publisher.jar.new" &&
  mv "$HOME/.fhir/tools/publisher/publisher.jar.new" "$HOME/.fhir/tools/publisher/publisher.jar"
```

On Windows, use PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.fhir\tools\publisher" | Out-Null
Invoke-WebRequest https://github.com/HL7/fhir-ig-publisher/releases/latest/download/publisher.jar `
  -OutFile "$HOME\.fhir\tools\publisher\publisher.jar.new"
if ($?) {
  Move-Item -Force "$HOME\.fhir\tools\publisher\publisher.jar.new" "$HOME\.fhir\tools\publisher\publisher.jar"
}
```

These commands download the latest release without verifying its checksum. For
a controlled environment, use an approved release and verify its checksum
against a trusted, independently obtained value before running it.

#### Build and check

From the repository root, run:

```sh
java -jar "$HOME/.fhir/tools/publisher/publisher.jar" -ig .
```

In PowerShell, use:

```powershell
java -jar "$HOME\.fhir\tools\publisher\publisher.jar" -ig .
```

The first build, or a build after clearing the cache, may need to download
dependencies. Open `output/index.html` to review the IG and inspect
`output/qa.txt` for errors, warnings, information messages, and broken links.
A successful command exit does not necessarily mean that QA reports no errors.
