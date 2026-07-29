# Test Runner Packet — S2-GE

## Commands
```powershell
node -e "const fs=require('fs');const h=fs.readFileSync('index.html','utf8'); const n=(h.match(/stage:\s*'nmap'/g)||[]).length; const b=(h.match(/stage:\s*'burp'/g)||[]).length; const t=(h.match(/stage:\s*'threat'/g)||[]).length; if(n<3||b<3||t<2){console.error({n,b,t}); process.exit(1)} console.log('stages',{n,b,t})"
```

Also browser checks:
- Offline (no CDN)
- blindSpot handoffs NMAP→Burp and Burp→Threat present in content
- R reset works
- Counter can reach 8/8
- Fallback complete
Note DRY_RUN_10MIN: if full 10-min narration cannot be timed, record functional dry-run evidence and mark timing human_needed

## Deliverable
.workflow/S2-GE/results/test-runner-result.md
