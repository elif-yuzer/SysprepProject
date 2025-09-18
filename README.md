$readmeContent = @"
# Sysprep Project

This project provides step-by-step instructions for running Windows Sysprep.

## Project Contents
- `README.md` – This document containing all instructions
- Optional: `SysprepInstructions.docx` – Step-by-step instructions in a Word document (if needed)

## Running Sysprep

1. Open **CMD** or **PowerShell** as an Administrator:

\`\`\`text
C:\Windows\System32\Sysprep\sysprep.exe
\`\`\`

2. In the **Sysprep** window:

- **System Cleanup Action:** Select **Enter System Out-of-Box Experience (OOBE)**  
- **Tick:** **Generalize**  
- **Shutdown Options:** **Shutdown** (since the image will be captured)  

3. Click **OK** → Windows will initiate the Sysprep process and then shut down the system.  

During the Sysprep process:

- The **SID** is reset  
- The **computer name** is reset  
- **IP settings** remain on **DHCP**

## Recommendations

- Always perform Sysprep in a **test environment** before deploying to production.  
- Adjust settings according to your system requirements.  
- If sharing files on GitHub, use **Git LFS** for large files (.wim, etc.).  

## License

MIT License
"@

# Dosyayı kaydet
$readmeContent | Out-File -FilePath "$projectPath\README.md" -Encoding UTF8
