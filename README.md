# ==========================================
# CyberArk API Key Onboarding Script
# TARGET: ApikeyDevops SAFE
# ==========================================

$PVWA = "https://EC2AMAZ-L6EO09G.Cyberarkdj.com/PasswordVault"
$CyberArkUser = "Administrator"

$SafeName = "ApikeyDevops"   # 🔥 UPDATED SAFE
$PlatformID = "WinDomain"    # Change if needed
$Address = "cyberarkdj.com"

# -----------------------------
# LOGIN
# -----------------------------
$Password = Read-Host "Enter CyberArk Password" -AsSecureString
$BSTR = [System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($Password)
$PlainPassword = [System.Runtime.InteropServices.Marshal]::PtrToStringAuto($BSTR)

$Body = @{
    username = $CyberArkUser
    password = $PlainPassword
} | ConvertTo-Json

try {
    $Token = Invoke-RestMethod -Method Post `
        -Uri "$PVWA/API/Auth/CyberArk/Logon" `
        -Body $Body `
        -ContentType "application/json"

    Write-Host "✅ Logged in successfully" -ForegroundColor Green
}
catch {
    Write-Host "❌ Login failed" -ForegroundColor Red
    Write-Host $_.Exception.Message -ForegroundColor Yellow
    exit
}

# -----------------------------
# API KEY ACCOUNTS
# -----------------------------
$ApiKeys = @(
    "api_aws_billing_prod",
    "api_azure_monitor_dev",
    "api_github_actions_ci",
    "api_servicenow_sync",
    "api_okta_reporting",
    "api_splunk_forwarder",
    "api_backup_service",
    "api_devops_pipeline",
    "api_hr_integration",
    "api_finance_reporting"
)

# -----------------------------
# ONBOARD LOOP
# -----------------------------
foreach ($key in $ApiKeys) {

    $payload = @{
        name       = $key
        address    = $Address
        userName   = $key
        platformId = $PlatformID
        safeName   = $SafeName   # 🔥 ALL GO HERE
        secretType = "password"
        secret     = "Cyberark1!"   # Change if needed
        secretManagement = @{
            automaticManagementEnabled = $true
        }
    } | ConvertTo-Json -Depth 5

    try {
        Invoke-RestMethod -Method Post `
            -Uri "$PVWA/API/Accounts" `
            -Headers @{ Authorization = $Token } `
            -Body $payload `
            -ContentType "application/json"

        Write-Host "✅ Onboarded: $key → $SafeName" -ForegroundColor Green
    }
    catch {
        Write-Host "❌ Failed: $key" -ForegroundColor Red
        Write-Host "Error: $($_.Exception.Message)" -ForegroundColor Yellow

        Add-Content -Path "api_onboarding_errors.log" `
            -Value "$(Get-Date) - $key - $($_.Exception.Message)"
    }
}

# -----------------------------
# LOGOFF (OPTIONAL)
# -----------------------------
try {
    Invoke-RestMethod -Method Post `
        -Uri "$PVWA/API/Auth/CyberArk/Logoff" `
        -Headers @{ Authorization = $Token } | Out-Null
}
catch {
    Write-Warning "Logoff failed (safe to ignore)"
}

Write-Host "🔥 ALL API KEYS ONBOARDED INTO $SafeName" -ForegroundColor Cyan
