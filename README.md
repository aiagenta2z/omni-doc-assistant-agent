# Omni Doc Assistant Agent omni-doc-assistant-agent
Omni Doc Assistant Agent Can do File Conversion(PDF,Images,Docx,PPTX,Spreadsheet, Markdown Text) and a lot of office work. You can boss `omni-doc-assistant-agent` around.

[Playground Website](https://agent.deepnlp.org/agent/ai-hub-admin/omni-doc-assistant-agent) | [AI Agent Marketplace](https://www.deepnlp.org/store/ai-agent) | [Agent Router API](https://www.deepnlp.org/agent/onekey-ai-agent-router)

<img src="https://raw.githubusercontent.com/aiagenta2z/omni-doc-assistant-agent/refs/heads/main/docs/merge_pdfs_result.png" style="height:400px;" alt="Omni File Convert Agent">


## Description
Omni Doc Assistant Agent Can Help users to convert input files from one format to others (pdfs, images, docxs, pptx, spreadhsheet). Resize Image (resize to 3:4, 1:1, etc) and send the file to your Email Address.


## Features

1. PDFS: Extract Text from PDFs, Merge several PDFs to single file, Convert pdfs to images(png,jpeg)
2. Images: Resize Image to ratio (3:4, 1:1) or specific size such as retina(width 706), Convert Image File Formats
3. Spreadsheet: Read/Write Spreadsheet, .xlsx.
4. Docx: TBD
5. PPTX: TBD


## Support Skills and Tools

**PDFS**
pdf_to_image
pdf_to_image_with_email
merge_pdfs
send_files_via_email

**Image**
image_resize
image_change_format

**Text**
convert_to_markdown

**Spreadsheet**
create_workbook
create_worksheet
read_data_from_excel
write_data_to_excel

## File Type Conversion Matrix

| Source \ Target | JPG | PNG | PDF | DOCX | PPTX | MD |
|:--- |:---:|:---:|:---:|:---:|:---:|:---:|
| **JPG** | - | ✅ | ✅ | ❌ | ❌ | ✅ |
| **PNG** | ✅ | - | ✅ | ❌ | ❌ | ✅ |
| **PDF** | ✅ | ✅ | - | ✅ | ✅ | ✅ |
| **DOCX** | ✅ | ✅ | ✅ | - | ✅ | ✅ |
| **PPTX** | ✅ | ✅ | ✅ | ✅ | - | ✅ |
| **XLSX** | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |

📖 Legend
* ✅ **Supported**: Conversion is fully automated via the agent.
* ❌ **Not Supported**: Direct conversion is currently unavailable.
* `-` **N/A**: Source and target formats are the same.


## Use Cases

### Use Case 1 PDFs: Merge A lot Small pdfs into single File 合并发票

q=merge these invoice fapiao pdfs into one single file and send to my Email at deepnlp_contact@126.com. Also Calculate the total expenses.

![merge pdfs](./docs/merge_pdfs_result.png)


### Use Case 2 PDF to Text

q=Extract the text first page of this paper: https://arxiv.org/abs/2006.11239


### Use Case 3 Image Resize
q=Resize this image to 3:4 width:height ratio


### Use Case 4 Image Format Change
q=Change this image from jpg to png








