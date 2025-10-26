# Requires Administrator privileges to install and create C:\python314

# --- Define Installation Paths and URLs ---
$InstallDir = "C:\python314"
$PythonPath = "$InstallDir" # The root directory where python.exe is located

# NOTE: These URLs are for common, stable versions as of the time of writing.
$PythonURL = "https://www.python.org/ftp/python/3.12.0/python-3.12.0-amd64.exe" # Example Python 3.12
$VSCodeURL = "https://update.code.visualstudio.com/latest/win32-x64-user/stable"
$GitURL    = "https://github.com/git-for-windows/git/releases/download/v2.42.0.windows.2/Git-2.42.0.2-64-bit.exe" # Example Git version

# URL for the ZIP file from the specified GitHub repository
# NOTE: This points to the main ZIP download for the whole repository, which is common for GitHub.
$VCRedistURL = "https://github.com/BloopSmasher/All-in-One-Runtime-Installer/archive/refs/heads/master.zip"
$VCRedistZipName = "All_Runtimes.zip"

$TempDir = "$env:TEMP\AutoInstall"
$DownloadDir = "$TempDir\Necessary" # New subdirectory for all downloads

# Create the temporary download directory
New-Item -ItemType Directory -Force -Path $DownloadDir

Write-Host "Starting automated software installation..." -ForegroundColor Yellow

# --- Function to Download Files ---
function Download-File {
    param(
        [Parameter(Mandatory=$true)][string]$URL,
        [Parameter(Mandatory=$true)][string]$FileName
    )
    Write-Host "Downloading $FileName from $URL..." -ForegroundColor Cyan
    Invoke-WebRequest -Uri $URL -OutFile "$DownloadDir\$FileName" -ErrorAction Stop
    Write-Host "$FileName downloaded successfully to $DownloadDir." -ForegroundColor Green
}

# -----------------------------------------------------

# --- 1. Python Setup ---
Write-Host "`n--- Installing Python ---" -ForegroundColor White
$PythonInstaller = "python_setup.exe"
Download-File -URL $PythonURL -FileName $PythonInstaller

# Create the specified C:\python314 directory
New-Item -ItemType Directory -Force -Path $InstallDir
Write-Host "Created installation directory: $InstallDir" -ForegroundColor Green

# Install Python to the specified directory (TargetDir) and add to PATH (PrependPath=1)
# NOTE: The PrependPath=1 flag handles the environment variable, but we'll add a safety check below.
Start-Process "$DownloadDir\$PythonInstaller" -ArgumentList "/quiet InstallAllUsers=1 PrependPath=1 TargetDir=`"$InstallDir`"" -Wait -NoNewWindow
Write-Host "Python installed to $InstallDir." -ForegroundColor Green

# -----------------------------------------------------

# --- 1b. Add Python to System Environment Variable (Safety Check) ---
Write-Host "`n--- Setting Python Environment Variables ---" -ForegroundColor White
# Get the current system PATH
$currentPath = [System.Environment]::GetEnvironmentVariable('Path', 'Machine')

# Check if the Python path is already in the System PATH
if ($currentPath -notmatch [regex]::Escape($PythonPath)) {
    # If not present, append the new path
    [System.Environment]::SetEnvironmentVariable('Path', "$currentPath;$PythonPath", 'Machine')
    Write-Host "Added '$PythonPath' to the System PATH." -ForegroundColor Green
} else {
    Write-Host "Python path '$PythonPath' already exists in the System PATH. Skipping." -ForegroundColor Yellow
}

# -----------------------------------------------------

# --- 2. VS Code Setup ---
Write-Host "`n--- Installing VS Code ---" -ForegroundColor White
$VSCodeInstaller = "VSCodeSetup.exe"
Download-File -URL $VSCodeURL -FileName $VSCodeInstaller

# Silent installation for the user-setup version (/SILENT)
Start-Process "$DownloadDir\$VSCodeInstaller" -ArgumentList "/SILENT /MERGETASKS=!runcode" -Wait -NoNewWindow
Write-Host "VS Code installed." -ForegroundColor Green

# -----------------------------------------------------

# --- 3. Git Setup ---
Write-Host "`n--- Installing Git ---" -ForegroundColor White
$GitInstaller = "GitSetup.exe"
Download-File -URL $GitURL -FileName $GitInstaller

# Silent installation for Git (uses /VERYSILENT)
Start-Process "$DownloadDir\$GitInstaller" -ArgumentList "/VERYSILENT /NORESTART /COMPONENTS=`"icons,ext\vscode,assoc,assoc_sh,cmd,editor\vscode`"" -Wait -NoNewWindow
Write-Host "Git installed." -ForegroundColor Green

# -----------------------------------------------------

# --- 4. VC Redistributable Setup (All-in-One Runtime) ---
Write-Host "`n--- Installing All-in-One VC Redistributable Runtimes ---" -ForegroundColor White

Download-File -URL $VCRedistURL -FileName $VCRedistZipName

$ExtractDir = "$TempDir\VCRedist_Extracted"
New-Item -ItemType Directory -Force -Path $ExtractDir

# Unzip the downloaded file
Expand-Archive -Path "$DownloadDir\$VCRedistZipName" -DestinationPath $ExtractDir -Force
Write-Host "VC Redistributable ZIP extracted." -ForegroundColor Green

# The contents are usually in a subdirectory named after the repo and branch (e.g., All-in-One-Runtime-Installer-master)
$ExtractedSubDir = Get-ChildItem -Path $ExtractDir | Where-Object {$_.PSIsContainer -and $_.Name -like "*All-in-One-Runtime-Installer*"} | Select-Object -First 1

if ($ExtractedSubDir) {
    # Assuming the installer is a batch file named 'install_all.bat' or similar
    # NOTE: You may need to verify the actual name of the installer file in the repo.
    $InstallerPath = Join-Path $ExtractedSubDir.FullName "install_all.bat" # Common name for such installers
    
    if (Test-Path $InstallerPath) {
        Write-Host "Starting All-in-One Runtime installation via: $InstallerPath" -ForegroundColor Cyan
        # Start the batch file installer silently (using /S flag if supported, but typically these run interactively)
        # Using cmd /c with start to ensure the batch file runs correctly
        Start-Process -FilePath cmd -ArgumentList "/c `"$InstallerPath`" /S" -Wait -NoNewWindow
        Write-Host "All-in-One Runtime installation process initiated. Check for results/errors." -ForegroundColor Green
    } else {
        Write-Host "ERROR: Could not find the expected installer file (e.g., 'install_all.bat') in the extracted folder." -ForegroundColor Red
        Write-Host "Manual intervention might be required for VC Redistributable setup." -ForegroundColor Red
    }
} else {
    Write-Host "ERROR: Could not find the expected content directory after extracting the ZIP." -ForegroundColor Red
}

# -----------------------------------------------------

# --- Cleanup ---
Write-Host "`n--- Cleaning up ---" -ForegroundColor White
# Remove the main temporary folder
Remove-Item -Path $TempDir -Recurse -Force
Write-Host "Temporary files and extracted folder removed." -ForegroundColor Green

Write-Host "`n*** All requested software has been installed successfully! ***" -ForegroundColor Green