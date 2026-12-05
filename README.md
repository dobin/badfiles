# badfiles

List of dangerous or potentially malicious file extensions.

Used for: 
* Content Filter Proxy blacklist
* Content Filter Proxy checks
* [Waasa](https://github.com/dobin/waasa)

Check it at: [badfiles.ch](https://github.com/dobin/badfiles)


## Where is the data coming from?

* [filesec.io](https://filesec.io) list
* [govcert.ch](https://govcert.ch/downloads/blocked-filetypes.txt) list 
* IOProtect.ch list
* Microsoft [Blocked attachments in Outlook/Onenote/Teams
](https://support.microsoft.com/en-us/office/blocked-attachments-in-outlook-434752e1-02d3-4e90-9124-8b81e49a8519)
* [michalzobec List of blocked file extensions](https://github.com/michalzobec/Security-Blocked-File-Extensions-Attachments)
* ChatGPT
* Me
* [Chrome Safe Browsing list](https://github.com/chromium/chromium/blob/main/components/safe_browsing/content/resources/download_file_types.asciipb)

## Extension data

[`info.json`](info.json) is the source of truth. Edit it directly; there is no YAML generation step. `waasa.json` is separate Windows file-association data.

### Specification for enrichment

Use one record per unique lowercase, dot-prefixed `Extension`. Describe ordinary behavior on current Windows. Mention a necessary application or user action, not a matrix of Windows versions. A historical report can establish observed use without establishing that its behavior still works today.

| Field | Meaning |
| --- | --- |
| `Description` | Short, neutral label identifying the format, e.g. “Microsoft Word macro-enabled document”. |
| `Common` | Would an ordinary corporate Windows user regularly encounter this file in everyday work, for example as a document, attachment, download, or desktop shortcut? An editorial yes/no judgment, not measured prevalence: `.docx` is true; `.dll` is false even though DLLs are installed on nearly every PC. This is not a risk rating or an allowlist. |
| `Notes` | One to three sentences explaining the specific risk and what must happen for it to arise. Distinguish opening a file from enabling content or launching a file inside it. Avoid generic warnings. |
| `Category` | One organizational label: `Executable`, `Script`, `Office`, `Archive`, `System`, `Web`, `Document`, `Code`, `Certificate`, or `Other`. Not a risk rating. |
| `Exec` | Can opening a delivered file lead to attacker-controlled code running on the recipient's Windows device through normal user-facing features? Launching an `.exe` qualifies, as does opening a `.zip` and launching a contained program. Opening an `.aspx` attachment in an editor does not: its server-side code requires deployment to an application server. Neither server-side execution nor a hypothetical parser flaw is sufficient. |
| `Container` | Can carry other files as content. This does not imply that opening the container executes them. |
| `RiskMechanisms` | Array of applicable mechanisms: `native-code`, `script`, `macro`, `embedded-object`, `container`, `launch-reference`, `configuration-change`, `external-resource`, `credential-exposure`. Use `container` consistently with `Container`. |
| `InitialAccessUse` | `observed` or `not-observed`, following the evidence rule below. Replaces `MitreInitialAccess`; retire `MitreExecution` without replacement. |
| `Sources` | Array of supporting URLs. Prefer format or vendor documentation for capabilities and dated incident reports or security research for initial access. Preserve existing `Chrome*` data independently. |

**Initial access evidence rule:** Use a rolling 15-year window. Mark `observed` if a source documents real-world initial access using this format or published research demonstrates its use for that purpose within the window. In `Notes`, distinguish a research demonstration from a reported incident. A blocklist entry, a speculative warning, or use only after compromise is not enough. Mark `not-observed` when a search finds no qualifying evidence; it does not mean “never used” or “safe”. Leave the field absent on entries not yet assessed rather than converting missing legacy values to `not-observed`.

**How to read `Exec`:** Yes does not mean automatic execution on double-click. A normal Run or Install action, an application trust prompt, or opening a runnable file presented by the handler can qualify. Notes identify the required action and any optional application. Merely reading source, manually invoking an interpreter, loading a library from another program, collecting credentials, or running code only on a server or inside an isolated guest does not qualify. A WAASA association identifies the handler, not what it does with the file.

Some records retain additional historical metadata, such as `WindowsBuiltin`, `BusinessCase`, and `Confidence`. These fields are not evidence of initial access.
