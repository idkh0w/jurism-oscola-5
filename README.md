# OSCOLA 5 for Jurism

A community CSL-M citation style for law students working with Malaysian, UK, European and international sources. Includes a single-file style and a modular style for Jurism.

**[Download the installation ZIP · v1.0.0](https://github.com/idkh0w/jurism-oscola-5/raw/refs/heads/main/JM-OSCOLA-5-CSL-M-v1.0.0.zip)** · [English guide](./START-HERE-en.txt) · [中文安装](#中文安装)

If GitHub opens a file preview, click **Download raw file**. Extract the ZIP and choose **one** installation method. Use a copy of your Word document for the first test.

| Choose | Install | Best for |
|---|---|---|
| **Portable** | One `.csl` file | A quick setup for coursework |
| **Modular** | Main style and 8 modules | Court codes for unreported ICJ judgments and US Supreme Court cases |

## Install

**Portable** — In Jurism, open **Edit → Preferences → Cite → Styles → +**. Choose `jm-oscola-5-portable.csl`. In Word, select **JM OSCOLA 5 Portable (CSL-M)** under **Document Preferences** and click **Refresh**.

**Modular**

1. Open **Edit → Preferences → Advanced → Files and Folders → Show Data Directory** in Jurism. Leave the folder open and quit Jurism.
2. Copy the eight files inside the supplied `style-modules` folder into the data directory’s `style-modules` folder. Create the folder if needed. Keep other modules in place.
3. Restart Jurism. Install only `jm-oscola-5-modular.csl` via **Cite → Styles → +**.
4. In Word, select **JM OSCOLA 5 Modular (CSL-M)** under **Document Preferences** and click **Refresh**.

**Set Jurisdiction on your cases, statutes and regulations.** Select Malaysia for Malaysian authorities. A blank field can cause the processor to use US formatting.

## Try two footnotes

Create a fictional Case record for *Tan v Lim*. Use **Malaysia** as the jurisdiction, **CA** as the court, **Tan** as the short title, **2023** as the year, **2** as the volume, **MLJ** as the reporter and **25** as the first page. Cite the **same record** twice.

| Footnote | Paragraph input | Expected result |
|---|---|---|
| 1 | `34, 39, 43-47` | *Tan v Lim* [2023] 2 MLJ 25 (CA) [34], [39], [43]–[47]. |
| 2 | `120-123` | *Tan* (n 1) [120]–[123]. |

## Coverage and limits

- **Malaysia** — MLJ, CLJ, MLRA, MLRH, MLJU, Syariah reports, federal and state legislation and regulations. Enter the correct court, state and report abbreviation.
- **UK, EU and international law** — UK neutral citations, the Official Journal, CJEU, ICJ, PCIJ, ICC, ECtHR, treaties and UN material. The US module handles common reported decisions.
- **Secondary sources** — Books, chapters, journal articles, websites and more. Review the combined list and separate the tables and bibliography as required.
- **Verification** — Tested with 143 citation groups and 126 list entries in two citeproc-js versions. The older CSL-M repository schema flags licence text, `document` and `event-title`. End-to-end testing in Windows Jurism and Word remains outstanding. Check the result against your course requirements and the [Oxford OSCOLA guide](https://www.law.ox.ac.uk/oscola).

## 中文安装

**[下载完整安装包](https://github.com/idkh0w/jurism-oscola-5/raw/refs/heads/main/JM-OSCOLA-5-CSL-M-v1.0.0.zip)**。解压后用浏览器打开 `START-HERE-zh.html`，可离线查看中文说明、字段填法和脚注示例。

- **单文件版**　进入 Jurism 的 **Edit → Preferences → Cite → Styles → +**，选取 `jm-oscola-5-portable.csl`。
- **模块版**　先打开 Jurism 数据目录并退出软件，把包内 `style-modules` 里的 8 个文件复制到数据目录下的同名文件夹。重启后只安装 `jm-oscola-5-modular.csl`。
- **Word**　在 **Document Preferences** 选择对应的 Portable 或 Modular 样式，点击 **Refresh**。判例和法规须填写 Jurisdiction，马来西亚资料选 Malaysia。第一次请在文档副本中试用。

## Credits and sharing

Adapted from [Arda Sezer’s OSCOLA 5 style](https://github.com/hasezer/Oscola-5-EU-Law-csl). Changes include Jurism’s CSL-M dispatch, eight jurisdiction modules, a portable variant, pinpoint formatting, subsequent citations and bilingual installation notes.

Shared for non-commercial use under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), in line with the [upstream repository licence](./LICENSE.md). The original style header also mentions CC BY-SA 3.0. Both notices are retained. Please preserve credit and licence terms when sharing adaptations.

This project is unofficial and is not endorsed by the University of Oxford or the Jurism project.
