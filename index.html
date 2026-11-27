<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Advanced Labs - Web App Relatório Portaria 62 v1.3.17</title>
  <style>
    :root{
      --purple:#6b3a8f;
      --purple-soft:#efe7f5;
      --ink:#202124;
      --muted:#5f6368;
      --line:#262626;
      --table-head:#d9d9d9;
      --paper:#fff;
      --screen-bg:#f4f1f7;
      --ok:#136f36;
      --bad:#a21515;
      --na:#6a6a6a;
      --warn:#a36a00;
      --radius:12px;
    }
    *{box-sizing:border-box}
    body{margin:0;background:var(--screen-bg);font-family:Arial,Helvetica,sans-serif;color:var(--ink)}
    .app-header{background:linear-gradient(135deg,#3f2356,#7e4fa1);color:#fff;padding:18px 28px;box-shadow:0 2px 16px rgba(0,0,0,.18)}
    .app-header h1{margin:0;font-size:24px;letter-spacing:.2px}.app-header p{margin:6px 0 0;opacity:.88}.version-badge{display:inline-block;margin-left:8px;padding:2px 7px;border:1px solid rgba(255,255,255,.45);border-radius:999px;font-size:11px;vertical-align:middle}.validator-box{border:1px solid #c8bfd2;background:#fbf9fd;border-radius:10px;padding:10px;margin:10px 0}.validator-box h4{margin:0 0 8px!important}.validator-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:7px}.validator-metric{border:1px solid #e1d9e8;border-radius:8px;padding:7px;background:#fff;font-size:11px;line-height:1.35}.validator-metric strong{display:block;color:#4b2367;margin-bottom:2px}.validator-alert{margin-top:8px;padding:8px;border-radius:8px;font-size:11px;line-height:1.4}.validator-alert.ok{background:#eaf6ee;color:#135d31;border:1px solid #b9dfc5}.validator-alert.bad{background:#fff0f0;color:#8f1717;border:1px solid #efc2c2}.validator-alert.warn{background:#fff9e8;color:#684500;border:1px solid #f1d18b}@media(max-width:720px){.validator-grid{grid-template-columns:1fr}}
    .app{max-width:1760px;margin:18px auto;padding:0 16px;display:grid;grid-template-columns:510px minmax(720px,1fr);gap:18px;align-items:start}
    .panel{background:#fff;border:1px solid #e3dbea;border-radius:var(--radius);box-shadow:0 2px 14px rgba(42,24,56,.08)}
    .sidebar{position:sticky;top:12px;max-height:calc(100vh - 24px);overflow:auto;padding:14px}.content{overflow:hidden}.toolbar{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:12px 16px;border-bottom:1px solid #e5e1ea;background:#fff}.toolbar h2{margin:0;color:#372344;font-size:18px}.btn-row{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px}
    button{border:0;background:var(--purple);color:#fff;border-radius:9px;padding:9px 12px;font-weight:700;cursor:pointer;box-shadow:0 1px 2px rgba(0,0,0,.12)}button:hover{filter:brightness(.96)}button.secondary{background:#4f6276}button.ghost{background:#fff;color:var(--purple);border:1px solid #cdbbdc}button.danger{background:#9b1c1c}button.small{font-size:12px;padding:6px 8px;border-radius:7px}
    .tabs{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:10px;position:sticky;top:0;background:#fff;padding:2px 0 8px;z-index:5}.tab-btn{background:#f7f3fa;color:#442753;border:1px solid #ddd0e8;box-shadow:none}.tab-btn.active{background:var(--purple);color:#fff;border-color:var(--purple)}.form-section{display:none}.form-section.active{display:block}.form-section h3{margin:14px 0 8px;font-size:16px;color:#4b2367;border-bottom:1px solid #e9e0ef;padding-bottom:6px}.form-section h4{margin:14px 0 6px;font-size:13px;text-transform:uppercase;letter-spacing:.04em;color:#6a3a88}.field{margin-bottom:9px}.field label{display:block;font-size:12px;color:#4b4b4b;font-weight:700;margin-bottom:4px}.field input,.field textarea,.field select{width:100%;border:1px solid #d5cedd;border-radius:8px;padding:8px;font:13px Arial,Helvetica,sans-serif;background:#fff}.field textarea{min-height:64px;resize:vertical}.grid-2{display:grid;grid-template-columns:1fr 1fr;gap:8px}.grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}.grid-4{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}.mini-note{font-size:11px;color:#666;line-height:1.35}.calc-box{border:1px dashed #c8bfd2;background:#fbf9fd;border-radius:10px;padding:9px;margin:8px 0;font-size:12px;color:#444}.form-table-wrap{overflow:auto;border:1px solid #ded6e6;border-radius:10px;background:#fff}.form-table{width:100%;border-collapse:collapse;font-size:12px}.form-table th,.form-table td{border:1px solid #ddd;padding:5px;text-align:center}.form-table th{background:#f0e9f5}.form-table input,.form-table select{min-width:74px;padding:5px;border-radius:6px}.image-slot{border:1px dashed #c7bbd3;background:#fcfaff;border-radius:10px;padding:9px;margin-bottom:8px}.image-slot img{max-width:100%;max-height:110px;display:block;margin:6px auto;border-radius:7px}.report-shell{background:#e9e4ee;padding:18px;overflow:auto}.report-page{position:relative;width:210mm;min-height:297mm;margin:0 auto 16px;background:var(--paper);box-shadow:0 2px 14px rgba(0,0,0,.18);padding:32mm 10mm 24mm;overflow:hidden}.report-header{position:absolute;left:10mm;right:10mm;top:8mm;height:22mm;display:flex;justify-content:space-between;align-items:flex-start;z-index:3}.report-title{font-size:21px;font-weight:700;margin-top:9px}.lab-logo{font-weight:900;color:var(--purple);font-size:27px;line-height:1.05;text-align:center;letter-spacing:1px}.lab-logo span{display:block;font-size:22px}.watermark{position:absolute;left:50%;top:50%;width:140%;text-align:center;transform:translate(-50%,-50%) rotate(-35deg);font-family:Georgia,serif;font-size:82px;color:rgba(107,58,143,.15);font-weight:700;letter-spacing:4px;pointer-events:none;z-index:0;white-space:nowrap;transform-origin:center center}.report-content{position:relative;z-index:1}.report-footer{position:absolute;left:9mm;right:9mm;bottom:7mm;text-align:center;color:#5d486e;z-index:2}.footer-note{font-size:8px;color:#111;line-height:1.2;margin-bottom:7px}.footer-lab{font-weight:900;font-size:16px;color:#6b4a7e;letter-spacing:.3px}.footer-address{font-size:10.5px}.revision{position:absolute;right:0;top:-4px;font-size:9px;font-weight:700;color:#111}.report-page h1{font-size:17px;line-height:1.28;text-transform:uppercase;margin:6px 0 28px}.report-page h2{font-size:17px;margin:17px 0 12px}.report-page h3{font-size:15px;margin:14px 0 8px}.report-page p{font-size:12px;line-height:1.35;margin:4px 0}.muted{color:var(--muted)}.indent{margin-left:18px}.report-table{width:100%;border-collapse:collapse;font-size:12px;margin:8px 0 14px;break-inside:avoid}.report-table th,.report-table td{border:1px solid #222;padding:4px 5px;text-align:center;vertical-align:middle}.report-table th{background:var(--table-head);font-weight:700}.report-table .title-row th{font-size:13px}.left{text-align:left!important}.center{text-align:center!important}.ok{color:var(--ok);font-weight:700}.bad{color:var(--bad);font-weight:700}.na{color:var(--na);font-weight:700}.warn{color:var(--warn);font-weight:700}.fig{margin:11px auto 17px;text-align:center;break-inside:avoid}.fig img{max-width:100%;max-height:72mm;object-fit:contain}.official-curve img{max-width:100%;max-height:125mm;width:auto;height:auto;object-fit:contain}.fig.placeholder{border:1px dashed #bbb;border-radius:8px;padding:18px;color:#777}.figcap{font-style:italic;color:#33506d;margin-top:4px;font-size:12px}.sig-grid{display:grid;grid-template-columns:1fr 1fr;gap:24px;margin-top:36px;font-size:12px;text-align:center}.sig{border-top:1px solid #222;padding-top:7px}.result-pill{display:inline-block;border-radius:999px;padding:2px 8px;font-weight:700}.pill-C{background:#e6f3eb;color:#136f36}.pill-NC{background:#fde8e8;color:#a21515}.pill-NA{background:#f0f0f0;color:#5d5d5d}.page-break{break-before:page;page-break-before:always}.small-text{font-size:10px}.status-panel{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin:8px 0}.status-card{border:1px solid #ddd;border-radius:8px;padding:8px;font-size:12px;background:#fafafa}.status-card strong{display:block;margin-bottom:4px}.empty-msg{border:1px dashed #aaa;padding:16px;text-align:center;color:#666;margin:8px 0;border-radius:8px}.notice{background:#fff9e8;border:1px solid #f1d18b;color:#684500;border-radius:10px;padding:10px;font-size:12px;line-height:1.35;margin-bottom:10px}.pdf-status{background:#f6f7fb;border:1px solid #d9dce8;border-radius:10px;padding:9px;white-space:pre-wrap;font-family:Consolas,monospace;font-size:11px;max-height:190px;overflow:auto}.extract-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}.cdl-preview{max-width:100%;max-height:170px;display:block;margin:8px auto;border-radius:7px;border:1px solid #ddd}
    .tab-actions{display:flex;flex-wrap:wrap;gap:6px;padding:9px;margin:0 0 12px;background:#f7f3fa;border:1px solid #e3dbea;border-radius:9px}.tab-actions .mini-note{width:100%}.tab-actions button{flex:1;white-space:nowrap}
    @media(max-width:1200px){.app{grid-template-columns:1fr}.sidebar{position:relative;top:0;max-height:none}.report-page{width:100%;min-height:297mm}.grid-4{grid-template-columns:repeat(2,1fr)}}
    @media(max-width:720px){.grid-2,.grid-3,.grid-4{grid-template-columns:1fr}.toolbar{flex-direction:column;align-items:flex-start}.report-shell{padding:8px}.report-page{padding-left:7mm;padding-right:7mm}.lab-logo{font-size:19px}.lab-logo span{font-size:15px}.report-title{font-size:15px}.watermark{font-size:48px}.report-table{font-size:10px}}
    @media print{
      body{background:#fff}.app-header,.sidebar,.toolbar,.no-print{display:none!important}.app,.content{display:block;max-width:none;margin:0;padding:0}.panel{border:0;box-shadow:none;border-radius:0}.report-shell{padding:0;background:#fff;overflow:visible}.report-page{width:210mm;min-height:297mm;margin:0;box-shadow:none;page-break-after:always;overflow:hidden}.report-page:last-child{page-break-after:auto}@page{size:A4;margin:0}
      button{display:none!important}
    }
  .sample-photo-grid{width:100%;table-layout:fixed;border-collapse:separate;border-spacing:3mm 3mm;break-inside:avoid;page-break-inside:avoid}
  .sample-photo-grid td{width:50%;vertical-align:top;padding:0;overflow-wrap:anywhere}
  .sample-photo-grid tr{break-inside:avoid;page-break-inside:avoid}
  .sample-fig{margin:0;text-align:center;break-inside:avoid;page-break-inside:avoid}
  .sample-photo-frame{height:85mm;display:flex;align-items:center;justify-content:center;overflow:hidden}
  .sample-fig img{display:block;max-width:100%;max-height:85mm;width:auto;height:auto;object-fit:contain;margin:auto}
  .sample-photo-empty{width:100%;height:100%;display:flex;align-items:center;justify-content:center;border:1px dashed #bbb;color:#777;font-size:12px}
  .sample-photo-grid .figcap{margin:2mm 0 1mm;line-height:1.25;overflow-wrap:anywhere}
  .ip-report-content{display:flow-root;overflow-wrap:anywhere}
  .ip-report-block{display:flow-root;break-inside:avoid;page-break-inside:avoid;margin-bottom:3mm}
  .ip-report-block h3{margin:3mm 0 1mm}
  .ip-report-block .report-table{margin:2mm 0 3mm}
  .ip-report-block p{margin:1mm 0}
  .ip-page-probe{position:absolute!important;left:-10000px!important;top:0!important;width:210mm!important;min-height:0!important;height:auto!important;padding:0 10mm!important;margin:0!important;box-shadow:none!important;visibility:hidden!important;pointer-events:none!important}

    .lab-logo.custom-logo{max-width:85mm;min-width:0;flex-shrink:1}.lab-logo.custom-logo img{display:block;width:auto;height:auto;max-width:82mm;max-height:15mm;object-fit:contain;margin:0 auto}.lab-logo.custom-logo span{font-size:11px;line-height:1.15;margin-top:2px;letter-spacing:0}.branding-preview{min-height:80px;display:flex;align-items:center;justify-content:center;border:1px solid #ded6e6;border-radius:8px;background:white;padding:12px;margin:8px 0;color:var(--purple);font-weight:900;font-size:22px}.branding-preview img{max-width:100%;max-height:95px;object-fit:contain}
</style>
</head>
<body>
<header class="app-header">
  <h1>Advanced Labs - Gerador de Relatório de Ensaio <span class="version-badge">v1.3.17</span></h1>
  <p>Web App offline para relatórios de luminárias públicas conforme Portaria Inmetro nº 62/2022, com cálculos, validação independente do .IES, fotos, legendas e exportação em PDF pelo navegador.</p>
</header>
<main class="app">
  <aside class="panel sidebar" id="formPanel"></aside>
  <section class="panel content">
    <div class="toolbar">
      <h2>Pré-visualização do relatório</h2>
      <div class="btn-row" style="margin:0">
        <button onclick="renderAll()">Atualizar cálculos</button>
        <button class="secondary" onclick="window.print()">Exportar PDF</button>
        <button class="secondary" onclick="downloadWord()">Exportar Word</button>
        <button class="ghost" onclick="downloadJson()">Exportar JSON completo</button>
        <button class="ghost" onclick="document.getElementById('jsonImport').click()">Importar JSON completo</button>
        <button class="danger" onclick="clearAllTabs()">Limpar todas as abas</button>
        <input id="jsonImport" type="file" accept=".json,application/json" hidden onchange="importJson(event)">
      </div>
    </div>
    <div class="report-shell" id="reportArea"></div>
  </section>
</main>
<script>
const harmonicOrders=[2,3,5,7,9,11,13,15,17,19,21,23,25,27,29,31,33,35,37,39];
const harmonicLimits={2:2,3:30,5:10,7:7,9:5,11:3,13:3,15:3,17:3,19:3,21:3,23:3,25:3,27:3,29:3,31:3,33:3,35:3,37:3,39:3};
const nominalCct={2700:[2580,2870],3000:[2870,3220],3500:[3220,3710],4000:[3710,4260],4500:[4260,4746],5000:[4746,5312],5700:[5312,6022],6500:[6022,7042]};
const eeMinMeasured={A:98,B:88,C:78,D:68};
const eeNominalClass={A:'EE ≥ 100',B:'90 ≤ EE < 100',C:'80 ≤ EE < 90',D:'70 ≤ EE < 80'};
const summaryRows=[
  ['4.2.1','Potência total do circuito','power'],
  ['4.2.2','Fator de potência','pf'],
  ['4.2.3','Tensão e corrente de saída','output'],
  ['4.2.4','Corrente de alimentação','inputCurrent'],
  ['4.2.4','Limite de harmônicas','harmonics'],
  ['4.2.5','Eficiência energética','efficiency'],
  ['4.2.6','TCC','tcc'],
  ['4.2.7','IRC','cri'],
  ['4.2.8','Manutenção do fluxo luminoso da luminária - desempenho do componente LED','tm21'],
  ['4.2.9','Qualificação do dispositivo de controle eletrônico CC ou CA para módulos de LED','driver'],
  ['4.2.10','Classificação das distribuições de intensidade luminosa','distribution'],
  ['4.2.11','Controle da distribuição luminosa','lightControl']
];
const COMPARISON_FIELDS=[
  ['flux','Fluxo luminoso (lm)',null,2],
  ['efficacy','Eficácia luminosa (lm/W)',null,2],
  ['photoPowerMeasured','Potência fotométrica (W)',null,2],
  ['powerMeasured','Potência elétrica (W)','power',2],
  ['pfMeasured','Fator de potência','pf',3],
  ['inputCurrentMeasured','Corrente de alimentação (A)','inputCurrent',3],
  ['voltageOutMeasured','Tensão de saída (Vcc)','voltageOut',2],
  ['currentOutMeasured','Corrente de saída (Acc)','currentOut',3],
  ['cctMeasured','TCC (K)','cct',0],
  ['criMeasured','IRC (Ra)',null,1],
  ['comparisonThd','THD (%)',null,2],
  ['comparisonAngle','Ângulo de máxima intensidade (°)',null,2]
];
function defaultComparison(){return {includeReport:'Sim',notes:'',...Object.fromEntries(COMPARISON_FIELDS.map(([k])=>[k,'']))}}
function thermalDefaults(){return{thermalLedScope:'',thermalDriverScope:'',thermalStart:'',thermalEnd:'',thermalAmbient:'',thermalVoltage:'',thermalLedModel:'',thermalLedBrand:'',thermalLifeMetric:'',thermalLifeHours:'',thermalTmp:'',thermalLedTemp:'',thermalLmTemp:'',thermalLedCurrent:'',thermalLmCurrent:'',thermalLmHours:'',thermalLmRef:'',thermalTmRef:'',thermalTmHours:'',thermalTmPercent:'',thermalLedEvidence:'',thermalLedConfirmed:'',thermalLedNote:'',thermalDriverModel:'',thermalDriverTc:'',thermalDriverLimit:'',thermalDriverRef:'',thermalDriverPoint:'',thermalDriverConfirmed:'',thermalDriverNote:''}}
function ipDefaults(){return {ipMode:"",ipDust:"",ipWater:"",ipDriverProof:"",ipDriverSolid:"",ipDriverWater:"",ipDustHours:"",ipWaterMinutes:"",ipWaterFlow:"",ipWaterDistance:"",ipWaterNozzle:"",ipNotes:"",ipDriverReference:""}}
function newSample(id){return{id,...thermalDefaults(),...ipDefaults(), serialNumber:'', manufacturingDate:'', powerMeasured:'', pfMeasured:'', voltageOutMeasured:'', currentOutMeasured:'', inputCurrentMeasured:'', flux:'', photoPowerMeasured:'', cctMeasured:'', criMeasured:'', comparisonThd:'', comparisonAngle:'',distType:'',distLong:'',iesResultJson:'',iesCurveData:'',iesCurveText:'',iesCurveCaption:''}}
function defaultState(){return{
  meta:{reportNo:'001/2026',revision:'Rev00',title:'ENSAIOS DE EFICIÊNCIA ENERGÉTICA E SEGURANÇA EM LUMINÁRIA PÚBLICA CONFORME PORTARIA INMETRO Nº 62 DE 17 DE FEVEREIRO DE 2022',testVoltage:'220Vac',issueDate:'',startDate:'',endDate:''},
  branding:{logoDataUrl:''},
  lab:{name:'ADVANCED LABS ENSAIOS E SERVIÇOS ESPECIALIZADOS LTDA',cnpj:'58.291.244/0001-50',address:'ROD PADRE HERVAL FONTANELLA – N° 11634 – CEP 88860-000 - DISTRITO INDUSTRIAL – SIDERÓPOLIS – SANTA CATARINA',phone:'(48)9 9655-5261',email:'tiago.lourenco@advancedlabs.net.br'},
  client:{name:'INSIGHT INDÚSTRIA DA ILUMINAÇÃO LTDA',address:'Rodovia Padre Herval Fontanella 308\nSiderópolis - SC\nCEP: 88860-000',contact:'Adriano da Silva Costa',phone:'',email:'adriano.costa@insightledbr.com.br'},
  sample:{quoteNumber:'',ocp:'',order:'01',receivedDate:'07/01/2026',manufacturer:'Insight LED',model:'IL-MIR-80W-4K',quantity:'3',serialText:'',manufacturingDate:'',batch:'Não consta',observation:'Luminárias LED destinadas à iluminação pública',voltageNominal:'100-277Vac',currentNominal:'371mA',powerNominal:'80W',frequencyNominal:'50 e 60Hz',ip:'IP66'},
  declared:{power:'80',pf:'0,98',voltageOut:'100',currentOut:'0,736',inputCurrent:'0,371',cct:'4000',criMin:'70',eeClass:'A',distType:'',distLong:'',cdlClass:''},
  comparison:defaultComparison(),
  criteria:{powerMaxPercent:'110',powerReviewMinPercent:'90',pfMin:'0,92',variationPercent:'10',missingDataObservation:'Os dados declarados não preenchidos não foram informados pelo fabricante ou não estão disponíveis na documentação apresentada.',measurementUncertainty:'A incerteza de medição associada aos resultados de eficiência energética apresentados neste relatório é estimada em ± 7,5 % do valor indicado.'},
  samples:['01','02','03'].map((id,i)=>({...newSample(id),serialNumber:'07012600000'+(i+1),manufacturingDate:'07/01/2026'})),
  harmonics:harmonicOrders.map(o=>({order:o,limit:harmonicLimits[o],values:{'01':'','02':'','03':''}})),
  manual:{tm21:'NA',tm21Text:'',driver:'NA',driverText:'',distribution:'C',distributionLong:'Tipo II',distributionTrans:'Média',distributionControl:'Limitada',lightControl:'C',lightControlText:'Limitada',curveText:'',go2000ReportedClass:'',go2000ReportedPercent:'',includeGo2000Diagnostic:'Não',conclusion:'Os resultados apresentados aplicam-se somente ao objeto ensaiado, nas condições informadas neste relatório.'},
  images:[],
  cdlImage:{caption:'Figura - Curva de distribuição luminosa',dataUrl:''},
  imports:{lastPhotoText:'',lastElectricText:'',lastCsvText:'',lastIesText:'',targetSample:'auto'},
  iesValidation:{available:false},
  signature:{responsible:'Tiago Lourenço',role:'Responsável Técnico',crea:''}
}}
const PHOTO_KINDS=['frontal','traseira','etiqueta','interna'];
function standardPhotoCaption(id,kind){return ({frontal:'Imagem frontal',traseira:'Imagem da parte traseira',etiqueta:'Imagem da etiqueta',interna:'Imagem interna / controlador'}[kind])+' da amostra '+id}
function syncStandardPhotos(source=state){const old=Array.isArray(source.images)?source.images:[],used=new Set(),result=[];for(const sample of source.samples){for(const kind of PHOTO_KINDS){const idx=old.findIndex((x,i)=>!used.has(i)&&String(x.sampleId)===String(sample.id)&&x.kind===kind);if(idx>=0)used.add(idx);const found=idx>=0?old[idx]:null;result.push({sampleId:String(sample.id),kind,caption:found?.caption||standardPhotoCaption(sample.id,kind),dataUrl:found?.dataUrl||''})}}old.forEach((x,i)=>{if(used.has(i))return;if(x.dataUrl||(!x.kind&&x.caption&&!/^Figura\s*\d+\s*[-–]\s*(Traseira da amostra|Parte frontal da amostra|Alojamento driver|Etiqueta de identificação)$/i.test(x.caption)))result.push({caption:x.caption||'Fotografia adicional',dataUrl:x.dataUrl||''})});source.images=result;return result}
function photoSlotsForm(){return state.images.map((img,i)=>`<div class="image-slot">${img.kind&&img.kind==='frontal'?`<h4>Amostra ${esc(img.sampleId)} – fotografias padrão</h4>`:!img.kind&&(i===0||state.images[i-1].kind)?'<h4>Fotografias adicionais</h4>':''}<div class="field"><label>Legenda</label><input data-path="images.${i}.caption" value="${esc(img.caption)}"></div><input type="file" accept="image/*" onchange="loadImage(event,${i})"><div class="btn-row"><button class="small ghost" onclick="clearImage(${i})">Limpar imagem</button>${img.kind?'':`<button class="small danger" onclick="removeImageSlot(${i})">Remover figura</button>`}</div>${img.dataUrl?`<img src="${esc(img.dataUrl)}" alt="${esc(img.caption)}">`:'<div class="mini-note">Sem imagem carregada.</div>'}</div>`).join('')}
function photoReportFigure(img,i){const caption='Figura '+(i+1)+' – '+(img.caption||'Fotografia');return `<figure class="fig sample-fig"><div class="sample-photo-frame">${img.dataUrl?`<img src="${esc(img.dataUrl)}" alt="${esc(caption)}">`:'<div class="sample-photo-empty">Imagem não carregada</div>'}</div><figcaption class="figcap">${esc(caption)}</figcaption></figure>`}
function photoReportGrid(photos){let rows='';for(let i=0;i<photos.length;i+=2){rows+=`<tr>${photos.slice(i,i+2).map(x=>`<td>${photoReportFigure(x.img,x.i)}</td>`).join('')}${i+1===photos.length?'<td></td>':''}</tr>`}return `<table class="sample-photo-grid" role="presentation"><tbody>${rows}</tbody></table>`}
function samplePhotoPages(){const pages=[];for(const s of state.samples){const photos=state.images.map((img,i)=>({img,i})).filter(x=>x.img.kind&&x.img.sampleId===String(s.id));pages.push(page(`<h2>Aspecto da amostra ${esc(s.id)}</h2>${photoReportGrid(photos)}`))}const extra=state.images.map((img,i)=>({img,i})).filter(x=>!x.img.kind);for(let i=0;i<extra.length;i+=4)pages.push(page(`<h2>Fotografias adicionais${i?' (continuação)':''}</h2>${photoReportGrid(extra.slice(i,i+4))}`));return pages}

let state;
try{state=JSON.parse(localStorage.getItem('advancedLabsReport62')||'null')||defaultState()}catch(e){state=defaultState()}
let currentTab='dados';
function migrateState(){const d=defaultState();const oldSample=state.sample||{};const oldSerial=String(oldSample.serialText||'');const serialById={};for(const m of oldSerial.matchAll(/AMOSTRA\s*(\d+)\s*:\s*([^;\n]+)/gi)){serialById[String(Number(m[1]))]=m[2].trim()};const oldSamples=Array.isArray(state.samples)?state.samples:[];if(oldSamples.length){state.samples=oldSamples.map((item,i)=>{const migrated={...newSample(item.id||String(i+1).padStart(2,'0')),...item};if(!Object.hasOwn(item,'serialNumber'))migrated.serialNumber=serialById[String(Number(item.id))]||(oldSamples.length===1?oldSerial.trim():'');if(!Object.hasOwn(item,'manufacturingDate'))migrated.manufacturingDate=oldSample.manufacturingDate||'';migrated.iesCurveData=validCurveImage(migrated.iesCurveData)?migrated.iesCurveData:'';return migrated})}state.branding={logoDataUrl:validLogo(state.branding?.logoDataUrl)?state.branding.logoDataUrl:''};state.meta={...d.meta,...(state.meta||{})};state.lab={...d.lab,...(state.lab||{})};state.client={...d.client,...(state.client||{})};state.sample={...d.sample,...(state.sample||{})};state.declared={...d.declared,...(state.declared||{})};state.criteria={...d.criteria,...(state.criteria||{})};state.comparison={...d.comparison,...(state.comparison||{})};state.manual={...d.manual,...(state.manual||{})};state.signature={...d.signature,...(state.signature||{})};state.iesValidation={...d.iesValidation,...(state.iesValidation||{})};if(!Array.isArray(state.samples)||!state.samples.length)state.samples=d.samples;if(!Array.isArray(state.harmonics)||!state.harmonics.length)state.harmonics=d.harmonics;if(!Array.isArray(state.images))state.images=d.images;if(!state.cdlImage)state.cdlImage={caption:'Figura - Curva de distribuição luminosa',dataUrl:''};if(!state.imports)state.imports={lastPhotoText:'',lastElectricText:'',lastCsvText:'',lastIesText:'',targetSample:'auto'};state.imports={lastPhotoText:'',lastElectricText:'',lastCsvText:'',lastIesText:'',targetSample:'auto',...(state.imports||{})};}
const legacyNeedsIes=!Object.hasOwn(state.iesValidation||{},'available');
migrateState();
function esc(v){return String(v??'').replace(/[&<>"']/g,m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#039;'}[m]))}
function nl(v){return esc(v).replace(/\n/g,'<br>')}
function num(v){if(v===null||v===undefined)return null;let s=String(v).trim();if(!s)return null;s=s.replace(/\s/g,'').replace(/[^0-9,\.\-]/g,''); if((s.match(/,/g)||[]).length===1 && (s.match(/\./g)||[]).length===0)s=s.replace(',','.'); else if(s.includes(',')&&s.includes('.'))s=s.replace(/\./g,'').replace(',','.'); let n=parseFloat(s);return Number.isFinite(n)?n:null}
function fmt(v,d=2){if(v===null||v===undefined||!Number.isFinite(v))return '';return v.toLocaleString('pt-BR',{minimumFractionDigits:d,maximumFractionDigits:d})}
function fmtFlex(v,d=2){if(v===null||v===undefined||!Number.isFinite(v))return '';return Number.isInteger(v)?v.toLocaleString('pt-BR'):v.toLocaleString('pt-BR',{minimumFractionDigits:0,maximumFractionDigits:d})}
function pct(meas,decl){const m=num(meas),d=num(decl);if(m===null||d===null||d===0)return null;return m/d*100}
function sampleIds(){return state.samples.map(s=>s.id)}
function ensureHarmonicSamples(){const ids=sampleIds();state.harmonics.forEach(r=>{if(!r.values)r.values={};ids.forEach(id=>{if(r.values[id]===undefined)r.values[id]=''});Object.keys(r.values).forEach(k=>{if(!ids.includes(k))delete r.values[k]})})}
function save(){localStorage.setItem('advancedLabsReport62',JSON.stringify(state))}
function getPath(path){return path.split('.').reduce((o,k)=>o?.[k],state)}
function setPath(path,value){const parts=path.split('.');let o=state;for(let i=0;i<parts.length-1;i++){o=o[parts[i]]}const oldValue=o[parts.at(-1)];const ipModeChanged=/^samples\.\d+\.ipMode$/.test(path)&&oldValue!==value;if(ipModeChanged&&Object.keys(ipDefaults()).some(k=>k!=='ipMode'&&String(o[k]??'').trim())){if(!confirm('Alterar a configuração IP limpará as avaliações e os parâmetros IP desta amostra para evitar reutilização indevida. Continuar?')){renderAll();return}Object.assign(o,ipDefaults())}o[parts.at(-1)]=value;if(/^samples\.\d+\.id$/.test(path)){for(const img of state.images){if(img.kind&&img.sampleId===String(oldValue)){if(img.caption===standardPhotoCaption(oldValue,img.kind))img.caption=standardPhotoCaption(value,img.kind);img.sampleId=String(value)}}}if(path==='sample.quantity'){syncSampleCountFromQuantity()}else if(path.match(/^samples\.\d+\.id$/)){ensureHarmonicSamples()}if(path==='sample.quantity'||/^samples\.\d+\.id$/.test(path))syncStandardPhotos();save();renderAll(ipModeChanged||path==='sample.quantity'||path.match(/^samples\.\d+\.id$/))}
function input(path,label,type='text',extra=''){return `<div class="field"><label>${label}</label><input ${type==='number'?'inputmode="decimal"':''} type="${type==='number'?'text':type}" data-path="${path}" value="${esc(getPath(path)||'')}" ${extra}></div>`}
function textarea(path,label){return `<div class="field"><label>${label}</label><textarea data-path="${path}">${esc(getPath(path)||'')}</textarea></div>`}
function select(path,label,opts){const val=getPath(path)||'';return `<div class="field"><label>${label}</label><select data-path="${path}">${opts.map(o=>`<option value="${esc(o)}" ${o===val?'selected':''}>${esc(o)||(path.startsWith('samples.')?'Não avaliado':path.startsWith('manual.')?'Não preenchido':'Não declarada')}</option>`).join('')}</select></div>`}
function section(id,title,html){return `<section class="form-section ${id===currentTab?'active':''}" data-section="${id}"><h3>${title}</h3>${tabActions(id)}${html}</section>`}
function buildForm(){syncSampleCountFromQuantity();syncStandardPhotos();ensureHarmonicSamples();const tabs=[['dados','Dados'],['criterios','Critérios'],['medicoes','Medições'],['harmonicas','Harmônicas'],['fotometria','Fotometria'],['termico','Térmico'],['protecao','Grau de proteção'],['comparacao','Valores declarados'],['importar','Importar arquivos'],['fotos','Fotos'],['final','Final'],['personalizacao','Personalização']];
let html=`<div class="tabs">${tabs.map(([id,t])=>`<button class="tab-btn ${id===currentTab?'active':''}" onclick="showTab('${id}',event)">${t}</button>`).join('')}</div>`;
html+=section('dados','Dados gerais do relatório',`
  <div class="notice"><b>Uso:</b> preencha os campos, clique em <b>Atualizar cálculos</b> e use <b>Exportar PDF</b>. O app roda localmente no navegador; as fotos e dados não são enviados para servidor.</div>
  <div class="grid-3">${input('meta.reportNo','Nº do relatório')}${input('meta.revision','Revisão')}${input('meta.testVoltage','Tensão de ensaio')}</div>
  ${textarea('meta.title','Título do relatório')}
  <h4>Laboratório</h4><div class="grid-2">${input('lab.name','Nome')}${input('lab.cnpj','CNPJ')}</div>${textarea('lab.address','Endereço')}<div class="grid-2">${input('lab.phone','Telefone')}${input('lab.email','E-mail')}</div>
  <h4>Cliente</h4>${input('client.name','Cliente')}${textarea('client.address','Endereço do cliente')}<div class="grid-3">${input('client.contact','Contato')}${input('client.phone','Telefone')}${input('client.email','E-mail')}</div>
  <h4>Amostra</h4><div class="grid-3">${input('sample.quoteNumber','Número do orçamento')}${input('sample.order','Pedido de ensaio')}${input('sample.receivedDate','Data de recebimento')}</div><div class="grid-2">${input('sample.manufacturer','Fabricante')}${input('sample.model','Modelo')}</div><div class="grid-2">${input('sample.quantity','Quantidade de amostras','number')}${input('sample.batch','Lote')}</div>
  <h4>Identificação individual das amostras</h4><div class="mini-note">Preencha o número de série e a data de fabricação de cada amostra. Data no formato DD/MM/AAAA.</div>${state.samples.map((s,i)=>`<div class="image-slot"><h4>Amostra ${esc(s.id)}</h4><div class="grid-2">${input('samples.'+i+'.serialNumber','Número de série')}${input('samples.'+i+'.manufacturingDate','Data de fabricação')}</div></div>`).join('')}${state.sample.ocp?`<div class="mini-note">Processo OCP do arquivo antigo (não convertido em orçamento): ${esc(state.sample.ocp)}</div>`:''}${state.sample.serialText&&!/AMOSTRA\s*\d+\s*:/i.test(state.sample.serialText)&&state.samples.length>1?`<div class="mini-note">Séries do arquivo antigo para conferência: ${esc(state.sample.serialText)}</div>`:''}${textarea('sample.observation','Observação')}<div class="grid-3">${input('sample.voltageNominal','Tensão nominal')}${input('sample.currentNominal','Corrente nominal')}${input('sample.powerNominal','Potência nominal')}</div><div class="grid-2">${input('sample.frequencyNominal','Frequência nominal')}${input('sample.ip','Grau de proteção')}</div>`);
html+=section('criterios','Dados declarados e critérios automáticos',`
  <div class="grid-4">${input('declared.power','Potência declarada (W)','number')}${input('criteria.powerMaxPercent','Limite superior (% da declarada)','number')}${input('declared.pf','FP declarado','number')}${input('criteria.pfMin','FP mínimo','number')}</div>
  <div class="grid-4">${input('declared.voltageOut','Tensão saída declarada (Vcc)','number')}${input('declared.currentOut','Corrente saída declarada (Acc)','number')}${input('declared.inputCurrent','Corrente alimentação declarada (A)','number')}${input('criteria.variationPercent','Variação ± (%)','number')}</div>
  <div class="grid-4">${input('declared.cct','TCC declarada (K)','number')}${input('declared.criMin','IRC mínimo (Ra)','number')}${select('declared.eeClass','Classe E.E declarada',['','A','B','C','D'])}${input('criteria.measurementUncertainty','Incerteza / observação')}</div>
  <h4>Classificação fotométrica declarada (elevação 0°)</h4><div class="grid-3">${select('declared.distType','Distribuição transversal declarada',['','Tipo I','Tipo II','Tipo III','Tipo IV','Tipo V'])}${select('declared.distLong','Distribuição longitudinal declarada',['','Curta','Média','Longa'])}${select('declared.cdlClass','Controle de distribuição declarado',['','Totalmente limitada','Limitada','Semilimitada','Não limitada'])}</div><div class="mini-note">Informe as categorias da documentação do fabricante. Categorias fora das Tabelas 7 e 8 não atendem ao RTQ para LED. A comparação é por igualdade de categoria; não confunda com requisitos de edital.</div>
  ${input('criteria.powerReviewMinPercent','Alerta interno de potência baixa (% da declarada; vazio desativa)','number')}
  <div class="mini-note">O alerta de potência baixa é apenas uma indicação para conferência, não um requisito do item 4.2.1 da Portaria 62/2022. O item estabelece somente um limite superior de 110%.</div>
  ${textarea('criteria.missingDataObservation','Observação para dados declarados não preenchidos')}
  <div class="mini-note">A observação será incluída automaticamente no relatório quando algum dado declarado estiver vazio. Campos vazios de medições não serão interpretados como ausência de manual.</div>
  <div class="calc-box">Critérios implementados: potência medida até o percentual máximo definido; FP mínimo; tensão/corrente de saída e corrente de alimentação dentro de ± variação; harmônicas por ordem; eficiência por classe declarada; TCC por tabela nominal/flexível; IRC mínimo; CDL do item 4.2.11 calculado independentemente do IES (80° a 90° e >90°), com inclusão conservadora de γ=80°.</div>`);
html+=section('medicoes','Medições elétricas por amostra',`
  <div class="btn-row"><button class="small" onclick="addSample()">Adicionar amostra</button><button class="small danger" onclick="removeSample()">Remover última</button></div>
  <div class="form-table-wrap"><table class="form-table"><thead><tr><th>Amostra</th><th>Potência medida (W)</th><th>FP medido</th><th>Tensão saída (Vcc)</th><th>Corrente saída (Acc)</th><th>Corrente alimentação (A)</th></tr></thead><tbody>${state.samples.map((s,i)=>`<tr><td><input data-path="samples.${i}.id" value="${esc(s.id)}"></td><td><input data-path="samples.${i}.powerMeasured" value="${esc(s.powerMeasured)}"></td><td><input data-path="samples.${i}.pfMeasured" value="${esc(s.pfMeasured)}"></td><td><input data-path="samples.${i}.voltageOutMeasured" value="${esc(s.voltageOutMeasured)}"></td><td><input data-path="samples.${i}.currentOutMeasured" value="${esc(s.currentOutMeasured)}"></td><td><input data-path="samples.${i}.inputCurrentMeasured" value="${esc(s.inputCurrentMeasured)}"></td></tr>`).join('')}</tbody></table></div>`);
html+=section('harmonicas','Limite de harmônicas - IEC 61000-3-2',`
  <div class="mini-note">Preencha em porcentagem da corrente de entrada na frequência fundamental. O resultado será NC se qualquer ordem ultrapassar o limite.</div>
  <div class="form-table-wrap"><table class="form-table"><thead><tr><th>Ordem</th><th>Limite (%)</th>${sampleIds().map(id=>`<th>Amostra ${esc(id)}</th>`).join('')}</tr></thead><tbody>${state.harmonics.map((r,ri)=>`<tr><td>${r.order}</td><td><input data-path="harmonics.${ri}.limit" value="${esc(r.limit)}"></td>${sampleIds().map(id=>`<td><input data-path="harmonics.${ri}.values.${id}" value="${esc(r.values[id]||'')}"></td>`).join('')}</tr>`).join('')}</tbody></table></div>`);
html+=section('fotometria','Fotometria, TCC, IRC e distribuição luminosa',`
  <h4>Fluxo, potência fotométrica, TCC e IRC por amostra</h4><div class="mini-note">A potência fotométrica vem do campo Input Watts do IES e é usada somente no cálculo de eficiência energética. A potência da aba Medições permanece independente (ensaio elétrico). Se o IES não informar potência válida, confira o arquivo ou preencha manualmente com o valor do ensaio fotométrico.</div><div class="form-table-wrap"><table class="form-table"><thead><tr><th>Amostra</th><th>Fluxo luminoso (lm)</th><th>Potência fotométrica (W)</th><th>TCC medida (K)</th><th>IRC medido (Ra)</th></tr></thead><tbody>${state.samples.map((s,i)=>`<tr><td>${esc(s.id)}</td><td><input data-path="samples.${i}.flux" value="${esc(s.flux)}"></td><td><input inputmode="decimal" data-path="samples.${i}.photoPowerMeasured" value="${esc(s.photoPowerMeasured)}"></td><td><input data-path="samples.${i}.cctMeasured" value="${esc(s.cctMeasured)}"></td><td><input data-path="samples.${i}.criMeasured" value="${esc(s.criMeasured)}"></td></tr>`).join('')}</tbody></table></div>

  <h4>Classificação e curvas por amostra</h4><div class="notice"><b>Curva de distribuição luminosa:</b> carregue a imagem oficial do goniofotômetro para cada amostra (PNG, JPG ou WebP). A geração automática da curva está temporariamente desativada. Os cálculos e classificações do IES continuam funcionando normalmente.</div>${state.iesValidation?.available&&!state.samples.some(s=>s.iesResultJson)?'<div class="validator-alert warn">O relatório anterior possuía apenas um IES global sem vínculo com a amostra. Reimporte cada IES para recuperar a classificação e a curva individual.</div>':''}
  <div class="notice">Cada IES fica associado exclusivamente à amostra de destino. A distribuição transversal e longitudinal calculada pelo algoritmo existente é uma estimativa; confira pela ABNT NBR 5101:2012 e ajuste os campos se necessário. A classificação declarada é preenchida em Critérios. Se o ensaio foi concluído e confirmou que a amostra não possui classificação, selecione “Sem classificação (confirmado)”. Deixe vazio somente se faltar avaliação ou houver erro de leitura. O CDL mantém a rotina de cálculo existente, que inclui 80° de forma conservadora.</div>
  ${state.samples.map((s,i)=>`<div class="validator-box"><h4>Amostra ${esc(s.id)}</h4><div class="grid-2">${select('samples.'+i+'.distType','Tipo encontrado',['','Tipo I','Tipo II','Tipo III','Tipo IV','Tipo V','Sem classificação (confirmado)'])}${select('samples.'+i+'.distLong','Longitudinal encontrada',['','Curta','Média','Longa','Sem classificação (confirmado)'])}</div>${iesValidationPanel(sampleIes(s))}<div class="mini-note">CDL encontrado: ${esc(sampleIes(s)?.controlClass||'Não avaliado')}</div>${textarea('samples.'+i+'.iesCurveText','Observações fotométricas da amostra')}${input('samples.'+i+'.iesCurveCaption','Legenda da curva')}<div class="field"><label for="curve-file-${i}">Imagem oficial da curva de distribuição luminosa — Amostra ${esc(s.id)}</label><input id="curve-file-${i}" type="file" accept="image/png,image/jpeg,image/webp" onchange="loadSampleCurve(event,${i})"></div><div class="btn-row"><button class="small ghost" onclick="clearSampleCurve(${i})">Remover imagem desta amostra</button></div>${validCurveImage(s.iesCurveData)?`<img class="cdl-preview" src="${esc(s.iesCurveData)}" alt="Curva amostra ${esc(s.id)}">`:'<div class="mini-note">Imagem oficial não carregada.</div>'}</div>`).join('')}
  <h4>Diagnóstico GO-2000 (opcional, referência geral)</h4><div class="grid-3">${input('manual.go2000ReportedClass','Classificação informada pelo GO-2000 (opcional)')}${input('manual.go2000ReportedPercent','Percentual informado pelo GO-2000 (opcional)','number')}${select('manual.includeGo2000Diagnostic','Incluir diagnóstico GO-2000 no relatório',['Não','Sim'])}</div>${textarea('manual.curveText','Observações gerais (não vinculadas a uma amostra)')}`);
html+=section('importar','Importar dados automaticamente de arquivos',`
  <div class="notice"><b>Importante:</b> CSV e IES tendem a ser mais confiáveis do que PDF, porque os dados vêm estruturados. PDF com texto selecionável também funciona, mas sempre confira os campos preenchidos antes de emitir o relatório. O arquivo .IES é exclusivamente fotométrico/CDL. Potência do item 4, fator de potência, tensões, correntes e harmônicas são importados somente de arquivos elétricos (CSV ou PDF). A potência do IES (Input Watts) é independente e usada exclusivamente no item 9, Eficiência energética. Se utilizou uma versão anterior, confira as medições existentes; use “Limpar esta aba” em Medições para remover dados de origem duvidosa antes de reimportar os arquivos elétricos.</div>
  <div class="grid-2"><div class="field"><label>Amostra destino para CSV/IES</label><select data-path="imports.targetSample"><option value="auto" ${(state.imports.targetSample||'auto')==='auto'?'selected':''}>Próxima amostra vazia</option>${state.samples.map(s=>`<option value="${esc(s.id)}" ${(state.imports.targetSample||'auto')===s.id?'selected':''}>Amostra ${esc(s.id)}</option>`).join('')}</select></div><div class="calc-box">Use uma amostra destino quando cada arquivo representar apenas uma luminária. Para importar vários arquivos, importe um de cada vez e altere a amostra destino, ou deixe em “Próxima amostra vazia”.</div></div>
  <div class="extract-grid"><div class="image-slot"><h4>CSV elétrico</h4><input type="file" accept=".csv,text/csv,text/plain" onchange="importCsvFile(event)"><div class="btn-row"><button class="small ghost" onclick="clearImportSource('lastCsvText')">Limpar arquivo</button></div><div class="mini-note">Reconhece o formato do LED Driver Tester/Everfine com seção <b>Steady Data</b> e <b>Harmonic Data</b>. Preenche P_in, PF_in, U_out, I_out, I_in, THD e harmônicas de corrente exclusivamente na amostra selecionada. Formatos não reconhecidos são recusados; não há preenchimento por tentativa.</div></div><div class="image-slot"><h4>IES fotométrico / CDL</h4><input type="file" accept=".ies,.ldt,text/plain" onchange="importIesFile(event)"><div class="btn-row"><button class="small ghost" onclick="clearImportSource('lastIesText')">Limpar arquivo</button></div><div class="mini-note">Lê fluxo e potência fotométrica (Input Watts) do IES para o item 9, gera a curva CDL e calcula de forma independente Tipo / Curta-Média-Longa / CDL conforme as faixas do item 4.2.11 da Portaria 62/2022. Também calcula, separadamente, um diagnóstico da hipótese legada do GO-2000 para distribuição Curta.</div></div></div>
  <div class="extract-grid"><div class="image-slot"><h4>PDF fotométrico</h4><input type="file" accept="application/pdf" onchange="importPdfFile(event,'photo')"><div class="btn-row"><button class="small ghost" onclick="clearImportSource('lastPhotoText')">Limpar arquivo</button></div><div class="mini-note">Tenta preencher somente fluxo luminoso, TCC e IRC por amostra.</div></div><div class="image-slot"><h4>PDF elétrico</h4><input type="file" accept="application/pdf" onchange="importPdfFile(event,'electric')"><div class="btn-row"><button class="small ghost" onclick="clearImportSource('lastElectricText')">Limpar arquivo</button></div><div class="mini-note">Tenta preencher potência, FP, tensão/corrente de saída, corrente de alimentação e harmônicas.</div></div></div>
  <div class="mini-note">Limpar arquivo remove apenas o arquivo/texto desta importação. Os resultados já preenchidos nas abas de ensaio são preservados.</div><div class="btn-row"><button class="small ghost" onclick="clearImportSource('all')">Limpar todos os arquivos desta aba</button></div>
  <h4>Colar texto/arquivo manualmente</h4><div class="grid-2"><div>${textarea('imports.lastCsvText','Texto do CSV elétrico')}<button class="small" onclick="applyElectricCsv(state.imports.lastCsvText)">Aplicar CSV elétrico</button></div><div>${textarea('imports.lastIesText','Texto do arquivo IES')}<button class="small" onclick="applyIesText(state.imports.lastIesText)">Aplicar IES</button></div></div>
  <div class="grid-2"><div>${textarea('imports.lastPhotoText','Texto do PDF fotométrico')}<button class="small" onclick="applyImportedText('photo',state.imports.lastPhotoText)">Aplicar texto fotométrico</button></div><div>${textarea('imports.lastElectricText','Texto do PDF elétrico')}<button class="small" onclick="applyImportedText('electric',state.imports.lastElectricText)">Aplicar texto elétrico</button></div></div>
  <h4>Status da importação</h4><div id="pdfImportStatus" class="pdf-status">Aguardando arquivo ou texto.</div>`);
html+=section('termico','Ensaios térmicos – LED e driver',thermalForm());
html+=section('comparacao','Verificação complementar — valores declarados e encontrados',`
  <div class="notice">Comparação informativa, independente dos critérios e da conclusão da Portaria 62. Preencha os valores da ficha técnica ou do fabricante. As medições já existentes são utilizadas automaticamente, sem alterar os resultados dos ensaios.</div>
  <div class="btn-row"><button class="small ghost" onclick="copyComparisonDeclared()">Copiar valores disponíveis de Critérios</button></div>
  <div class="grid-2">${COMPARISON_FIELDS.map(([k,label])=>input('comparison.'+k,label,'number')).join('')}</div>
  <h4>Medições complementares manuais (opcionais)</h4>
  <div class="mini-note">THD e ângulo de máxima intensidade: informe os resultados por amostra conforme o respectivo ensaio. Estes campos não são preenchidos automaticamente nesta versão.</div>
  <div class="form-table-wrap"><table class="form-table"><thead><tr><th>Amostra</th><th>THD (%)</th><th>Ângulo (°)</th></tr></thead><tbody>${state.samples.map((s,i)=>`<tr><td>${esc(s.id)}</td><td><input inputmode="decimal" data-path="samples.${i}.comparisonThd" value="${esc(s.comparisonThd)}"></td><td><input inputmode="decimal" data-path="samples.${i}.comparisonAngle" value="${esc(s.comparisonAngle)}"></td></tr>`).join('')}</tbody></table></div>
  <h4>Comparação automática</h4><div class="mini-note">Desvio (%) = (encontrado − declarado) / declarado × 100. Sem tolerância automática; não constitui decisão de conformidade.</div>
  <div id="comparisonPreview"></div>
  ${select('comparison.includeReport','Incluir verificação complementar no relatório',['Sim','Não'])}
  ${textarea('comparison.notes','Observações complementares / fonte dos dados declarados')}
`);
html+=section('protecao','Grau de proteção – Segurança',ipForm());
html+=section('fotos','Fotos e legendas',`
  <div class="mini-note">As imagens são incorporadas ao relatório em base64 para sair no PDF. Use fotos comprimidas para evitar arquivo muito pesado.</div>
  <div class="btn-row"><button class="small" onclick="addImageSlot()">Adicionar figura</button></div>
  <div class="mini-note">Quatro fotografias padrão por amostra (frontal, traseira, etiqueta e interior/controlador), em grade 2 × 2 no relatório. Fotos antigas sem vínculo ficam em Fotografias adicionais.</div>${photoSlotsForm()}`);
html+=section('personalizacao','Personalização da identidade visual',brandingForm());
html+=section('final','Conclusão e assinatura',`
  ${textarea('manual.conclusion','Conclusão / observações finais')}
  <div class="grid-3">${input('signature.responsible','Responsável')}${input('signature.role','Função')}${input('signature.crea','CREA / identificação')}</div>
`);
document.getElementById('formPanel').innerHTML=html;document.querySelectorAll('[data-path]').forEach(el=>el.addEventListener(el.tagName==='SELECT'||el.dataset.path==='sample.quantity'||/^samples\.\d+\.id$/.test(el.dataset.path)?'change':'input',ev=>setPath(ev.target.dataset.path,ev.target.value)))}
function showTab(id,ev){currentTab=id;document.querySelectorAll('.form-section').forEach(s=>s.classList.toggle('active',s.dataset.section===id));document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));ev?.target?.classList.add('active')}
function syncSampleCountFromQuantity(){let q=Math.max(1,Math.min(12,Math.round(num(state.sample.quantity)||1)));while(state.samples.length<q){state.samples.push(newSample(String(state.samples.length+1).padStart(2,'0')))}while(state.samples.length>q){state.samples.pop()}state.sample.quantity=String(q);ensureHarmonicSamples()}
function addSample(){const next=String(state.samples.length+1).padStart(2,'0');state.samples.push(newSample(next));state.sample.quantity=String(state.samples.length);ensureHarmonicSamples();syncStandardPhotos();save();renderAll()}
function removeSample(){if(state.samples.length<=1)return alert('Mantenha pelo menos uma amostra.');state.samples.pop();state.sample.quantity=String(state.samples.length);ensureHarmonicSamples();syncStandardPhotos();save();renderAll()}
function addImageSlot(){const n=state.images.length+1;state.images.push({caption:`Figura ${n} - Descrição da imagem`,dataUrl:''});save();renderAll()}
function removeImageSlot(i){if(state.images[i]?.kind)return;state.images.splice(i,1);save();renderAll()}
function clearImage(i){state.images[i].dataUrl='';save();renderAll()}
function loadImage(ev,i){const f=ev.target.files[0];if(!f)return;const reader=new FileReader();reader.onload=e=>{state.images[i].dataUrl=e.target.result;save();renderAll()};reader.readAsDataURL(f)}
function loadCdlImage(ev){const f=ev.target.files[0];if(!f)return;const reader=new FileReader();reader.onload=e=>{state.cdlImage.dataUrl=e.target.result;save();renderAll()};reader.readAsDataURL(f)}
function clearCdlImage(){state.cdlImage.dataUrl='';save();renderAll()}

function clearImportSource(key){const keys=['lastCsvText','lastIesText','lastPhotoText','lastElectricText'];if(key!=='all'&&!keys.includes(key))return;if(key==='all')keys.forEach(k=>state.imports[k]='');else state.imports[key]='';save();renderAll();setImportStatus('Arquivo(s) e texto(s) removidos. Os dados já aplicados ao relatório foram preservados.')}
function setImportStatus(msg){const el=document.getElementById('pdfImportStatus');if(el)el.textContent=msg;else console.log(msg)}
function loadPdfJs(){return new Promise((resolve,reject)=>{if(window.pdfjsLib)return resolve(window.pdfjsLib);const sc=document.createElement('script');sc.src='https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js';sc.onload=()=>{pdfjsLib.GlobalWorkerOptions.workerSrc='https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';resolve(pdfjsLib)};sc.onerror=()=>reject(new Error('Não foi possível carregar a biblioteca PDF.js. Verifique a internet ou cole o texto do PDF manualmente.'));document.head.appendChild(sc)})}
async function readPdfText(file){const pdfjs=await loadPdfJs();const buf=await file.arrayBuffer();const pdf=await pdfjs.getDocument({data:buf}).promise;let out='';for(let p=1;p<=pdf.numPages;p++){const page=await pdf.getPage(p);const content=await page.getTextContent();out+='\n--- Página '+p+' ---\n'+content.items.map(it=>it.str).join(' ')}return out}
async function importPdfFile(ev,kind){const f=ev.target.files[0];if(!f)return;setImportStatus('Lendo '+f.name+' ...');try{const text=await readPdfText(f);if(kind==='photo')state.imports.lastPhotoText=text;else state.imports.lastElectricText=text;const msg=applyImportedText(kind,text,true);save();renderAll();currentTab='importar';setTimeout(()=>setImportStatus(msg),50)}catch(err){setImportStatus('Erro: '+err.message+'\nAlternativa: abra o PDF, selecione o texto, copie e cole no campo correspondente para usar o parser sem biblioteca externa.')}}

function readTextFile(file){return new Promise((resolve,reject)=>{const r=new FileReader();r.onload=e=>resolve(String(e.target.result||''));r.onerror=()=>reject(new Error('Não foi possível ler o arquivo.'));r.readAsText(file,'utf-8')})}
async function importCsvFile(ev){const f=ev.target.files[0];if(!f)return;const target=resolveElectricTarget();if(!target){setImportStatus('Selecione uma amostra destino válida. Nenhuma medição foi alterada.');ev.target.value='';return}setImportStatus('Lendo CSV elétrico '+f.name+' para a amostra '+target.id+' ...');try{const text=await readTextFile(f);if(!state.samples.includes(target))throw new Error('A amostra destino foi removida ou o relatório foi substituído durante a leitura.');state.imports.lastCsvText=text;const msg=applyElectricCsv(text,true,target);save();renderAll();setImportStatus(f.name+' — '+msg)}catch(err){setImportStatus('Erro ao ler CSV: '+err.message)}finally{ev.target.value=''}}
async function importIesFile(ev){const f=ev.target.files[0];if(!f)return;setImportStatus('Lendo arquivo IES '+f.name+' ...');try{const text=await readTextFile(f);state.imports.lastIesText=text;const msg=applyIesText(text,true);save();renderAll();currentTab='importar';setTimeout(()=>setImportStatus(msg),50)}catch(err){setImportStatus('Erro ao ler IES: '+err.message)}}
function guessDelimiter(line){const cands=[';','\t',','];let best=';',max=-1;cands.forEach(d=>{const re=d==='\t'?/\t/g:new RegExp('\\'+d,'g');const n=(String(line||'').match(re)||[]).length;if(n>max){max=n;best=d}});return best}
function parseCsvLine(line,delim){const out=[];let cur='',q=false;for(let i=0;i<line.length;i++){const ch=line[i];if(ch==='"'){if(q&&line[i+1]==='"'){cur+='"';i++}else q=!q}else if(ch===delim&&!q){out.push(cur.trim());cur=''}else cur+=ch}out.push(cur.trim());return out}
function csvRows(text){const lines=String(text||'').replace(/^\ufeff/,'').split(/\r\n|\n|\r/).filter(l=>l.trim());if(!lines.length)return[];const candidates=[';','\t',','].map(d=>{const rows=lines.map(l=>parseCsvLine(l,d));const score=rows.reduce((n,r)=>{const keys=r.map(normKey);const steady=keys.some(k=>/^(p in(?: w)?|input power(?: w)?|potencia de entrada(?: w)?)$/.test(k))&&keys.some(k=>/^(pf in|pf|fp|power factor|fator de potencia)$/.test(k));const harm=keys.some(k=>/^(harm num|ordem|harmonic order|order)$/.test(k))&&keys.some(k=>/relative harm|curr harm|harmonica|harmonic|percentual/.test(k));return n+(steady?1000:0)+(harm?1000:0)+(r.length>1?Math.min(r.length,30):0)},0);return {rows,score}});candidates.sort((a,b)=>b.score-a.score);return candidates[0].rows}
function normKey(s){return String(s||'').toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'').replace(/[^a-z0-9]+/g,' ').trim()}
function findHeaderIndex(headers,patterns){return headers.findIndex(h=>patterns.some(p=>p.test(normKey(h))))}
function firstNumericCell(row){for(const c of row){const v=num(c);if(v!==null)return v}return null}
function getImportTargetIndex(kind='electric'){const target=state.imports?.targetSample||'auto';if(target&&target!=='auto'){const idx=state.samples.findIndex(s=>s.id===target);if(idx>=0)return idx}let idx=-1;if(kind==='ies'){return state.samples.findIndex(s=>!s.iesResultJson)}else if(kind==='photo'){idx=state.samples.findIndex(s=>num(s.flux)===null)}else{idx=state.samples.findIndex(s=>!s.powerMeasured||!s.pfMeasured||!s.voltageOutMeasured||!s.currentOutMeasured||!s.inputCurrentMeasured)}return idx>=0?idx:0}
function csvCellNum(row,idx){if(idx<0||idx>=row.length)return null;const raw=String(row[idx]??'').trim().replace(/\s/g,'');if(!/^[+-]?(?:\d+(?:[.,]\d+)?|[.,]\d+)(?:e[+-]?\d+)?$/i.test(raw))return null;const v=Number(raw.replace(',','.'));return Number.isFinite(v)?v:null}
function setSampleField(sample,field,value,digits=3,overwrite=true){if(value===null||value===undefined||!Number.isFinite(value))return 0;if(!overwrite&&sample[field])return 0;sample[field]=fmtFlex(value,digits);return 1}
function extractLedDriverSteady(rows){const headerIndex=rows.findIndex(r=>normKey(r[0])==='input vol'&&normKey(r[1])==='load'&&r.some(c=>/p[_\s]*in/i.test(c))&&r.some(c=>/pf[_\s]*in/i.test(c)));if(headerIndex<0)return null;const headers=rows[headerIndex];const idx={uin:findHeaderIndex(headers,[/^u in v$/,/input voltage/]),iin:findHeaderIndex(headers,[/^i in a$/,/input current/]),pin:findHeaderIndex(headers,[/^p in w$/,/input power/]),pf:findHeaderIndex(headers,[/^pf in$/,/power factor/]),freq:findHeaderIndex(headers,[/^f hz$/,/frequency/]),uthd:findHeaderIndex(headers,[/^uthd iec/]),ithd:findHeaderIndex(headers,[/^ithd iec/]),eff:findHeaderIndex(headers,[/^eff/]),uout:findHeaderIndex(headers,[/^u out v$/,/output voltage/]),iout:findHeaderIndex(headers,[/^i out a$/,/output current/]),pout:findHeaderIndex(headers,[/^p out w$/,/output power/])};const data=[];for(let i=headerIndex+1;i<rows.length;i++){const r=rows[i];const key=normKey(r[0]);if(key.includes('steady state input wave')||key.includes('harmonic data')||key.includes('start data'))break;if(!r.some(c=>String(c).trim()))continue;if(key.includes('steady state')||key.includes('vol adjustment')||key.includes('load adjustment'))data.push(r)}const withPower=data.filter(r=>csvCellNum(r,idx.pin)!==null||csvCellNum(r,idx.pf)!==null);if(!withPower.length)return null;let row=withPower.find(r=>/220\s*v\s*steady\s*state/i.test(r[0]||'')&&/mid\s*load/i.test(r[1]||''))||withPower.find(r=>/220\s*v/i.test(r[0]||''))||withPower[0];return{headers,idx,row,headerIndex,description:[row[0],row[1]].filter(Boolean).join(' / ')}}
function applyLedDriverSteadyToSample(parsed,sample){const r=parsed.row,idx=parsed.idx;let changed=0;changed+=setSampleField(sample,'powerMeasured',csvCellNum(r,idx.pin),3,true);changed+=setSampleField(sample,'pfMeasured',csvCellNum(r,idx.pf),3,true);changed+=setSampleField(sample,'voltageOutMeasured',csvCellNum(r,idx.uout),2,true);changed+=setSampleField(sample,'currentOutMeasured',csvCellNum(r,idx.iout),3,true);changed+=setSampleField(sample,'inputCurrentMeasured',csvCellNum(r,idx.iin),3,true);return changed}
function extractLedDriverHarmonics(rows){const headerIndex=rows.findIndex(r=>/^(harm num|harmonic order|ordem)$/.test(normKey(r[0]))&&r.some(c=>/curr harm|current harm|corrente harmonica/.test(normKey(c))));if(headerIndex<0)return null;const headers=rows[headerIndex];const orderIdx=0;const currIdx=findHeaderIndex(headers,[/^curr harm a$/,/^current harm(?:onic)? a$/,/^corrente harmonica a$/]);let currentRelativeIdx=headers.findIndex((h,i)=>currIdx>=0&&i>currIdx&&/^relative harm/.test(normKey(h)));if(currentRelativeIdx<0)currentRelativeIdx=findHeaderIndex(headers,[/^current (?:relative harm|harmonic percent|harmonic percentage)/,/^curr harm percent/,/^corrente harmonica percentual/]);if(currentRelativeIdx<0)return null;const values={};for(let i=headerIndex+1;i<rows.length;i++){const r=rows[i];const order=csvCellNum(r,orderIdx);if(!Number.isInteger(order)||order<1||order>100)break;const val=csvCellNum(r,currentRelativeIdx);if(val!==null&&val>=0&&val<=100)values[order]=val}return Object.keys(values).length?{headerIndex,values,currentRelativeIdx}:null}
function applyLedDriverHarmonics(parsed,sampleId){let changed=0;if(!parsed)return 0;state.harmonics.forEach(row=>{const val=parsed.values[row.order];if(val!==undefined){row.values[sampleId]=fmtFlex(val,2);changed++}});return changed}
function resolveElectricTarget(){const target=String(state.imports?.targetSample||'auto');if(target!=='auto')return state.samples.find(s=>String(s.id)===target)||null;return state.samples.find(s=>['powerMeasured','pfMeasured','voltageOutMeasured','currentOutMeasured','inputCurrentMeasured'].every(k=>num(s[k])===null)&&state.harmonics.every(r=>num(r.values?.[s.id])===null))||null}
function parseGenericElectric(rows){const aliases={powerMeasured:[/^potencia(?: (?:medida|ativa|de entrada|total|do circuito))?(?: w)?$/,/^p in(?: w)?$/,/^input power(?: w)?$/,/^active power(?: w)?$/,/^power(?: w)?$/,/^p w$/,/^watts?$/],pfMeasured:[/^fator de potencia(?: medido)?$/,/^power factor$/,/^fp$/,/^pf(?: in)?$/],voltageOutMeasured:[/^tensao (?:de )?saida(?: medida)?(?: v(?:cc|dc)?)?$/,/^output voltage(?: v)?$/,/^[uv] out(?: v)?$/,/^vout$/,/^vdc$/],currentOutMeasured:[/^corrente (?:de )?saida(?: medida)?(?: a(?:cc|dc)?)?$/,/^output current(?: a)?$/,/^i out(?: a)?$/,/^iout$/],inputCurrentMeasured:[/^corrente (?:de )?(?:alimentacao|entrada)(?: medida)?(?: a)?$/,/^input current(?: a)?$/,/^i in(?: a)?$/,/^iin$/],comparisonThd:[/^ithd(?: iec)?(?: percent)?$/,/^thd(?: i| corrente)?(?: percent)?$/]};
for(let hi=0;hi<rows.length;hi++){const headers=rows[hi];const idx=Object.fromEntries(Object.entries(aliases).map(([k,p])=>[k,findHeaderIndex(headers,p)]));const harmonicCols=headers.map((h,i)=>({i,m:normKey(h).match(/^(?:h|harmonica|harmonic|ordem)\s*(\d{1,2})(?: percent)?$/)})).filter(x=>x.m);if(idx.powerMeasured<0&&idx.pfMeasured<0&&idx.voltageOutMeasured<0&&idx.currentOutMeasured<0&&idx.inputCurrentMeasured<0&&!harmonicCols.length)continue;
const data=[];for(let i=hi+1;i<rows.length;i++){const r=rows[i];if(r.length!==headers.length||!Object.values(idx).some(j=>csvCellNum(r,j)!==null)&&!harmonicCols.some(x=>csvCellNum(r,x.i)!==null))break;data.push(r)}if(data.length!==1)return {error:'CSV genérico contém '+data.length+' linhas de medição. Exporte uma única medição por arquivo ou use o formato Everfine Steady Data. Nenhum dado foi alterado.'};const row=data[0];const fields={};Object.entries(idx).forEach(([k,j])=>{const v=csvCellNum(row,j);if(v!==null)fields[k]=v});const harmonics={};harmonicCols.forEach(x=>{const v=csvCellNum(row,x.i);if(v!==null&&v>=0&&v<=100)harmonics[Number(x.m[1])]=v});return {fields,harmonics}}
// tabela vertical de harmônicas: somente com cabeçalho de ordem e percentual de corrente explícitos
for(let hi=0;hi<rows.length;hi++){const headers=rows[hi];const orderIdx=findHeaderIndex(headers,[/^ordem$/,/^order$/,/^harm num$/,/^harmonic order$/]);const valueIdx=findHeaderIndex(headers,[/^corrente harmonica percentual$/,/^harmonica percentual$/,/^percentual(?: de corrente)?$/,/^current harmonic percent(?:age)?$/,/^harmonic percent(?:age)?$/]);if(orderIdx<0||valueIdx<0)continue;const harmonics={};for(const r of rows.slice(hi+1)){const o=csvCellNum(r,orderIdx),v=csvCellNum(r,valueIdx);if(!Number.isInteger(o)||o<1||o>100)break;if(v!==null&&v>=0&&v<=100)harmonics[o]=v}if(Object.keys(harmonics).length)return {fields:{},harmonics}}return null}
function looksLikeIes(text){return /^\s*(?:IESNA:|IES:|LM-63)/im.test(String(text||''))||/^\s*TILT\s*=/im.test(String(text||''))}
function applyElectricCsv(text,skipRender=false,selectedSample=null){const finish=msg=>{setImportStatus(msg);return msg};if(looksLikeIes(text))return finish('Arquivo IES fotométrico: use a importação IES. Nenhuma medição elétrica foi alterada.');if(!text||!text.trim())return finish('Nenhum CSV para aplicar.');const sample=selectedSample||resolveElectricTarget();if(!sample||!state.samples.includes(sample))return finish('Não há amostra vazia ou a seleção é inválida. Selecione explicitamente a amostra destino. Nenhuma medição foi alterada.');const rows=csvRows(text);if(!rows.length)return finish('CSV vazio ou inválido.');const steady=extractLedDriverSteady(rows),harmonic=extractLedDriverHarmonics(rows);let fields={},harmonics={},description='';if(steady||harmonic){description='CSV LED Driver Tester/Everfine';if(steady){const mapping={powerMeasured:'pin',pfMeasured:'pf',voltageOutMeasured:'uout',currentOutMeasured:'iout',inputCurrentMeasured:'iin',comparisonThd:'ithd'};Object.entries(mapping).forEach(([k,j])=>{const v=csvCellNum(steady.row,steady.idx[j]);if(v!==null)fields[k]=v});description+=' — '+steady.description}if(harmonic)harmonics=harmonic.values}else{const generic=parseGenericElectric(rows);if(generic?.error)return finish(generic.error);if(!generic)return finish('Formato CSV não reconhecido. Nenhuma medição foi alterada. Use um CSV Everfine com Steady Data/Harmonic Data ou cabeçalhos elétricos explícitos.');({fields,harmonics}=generic);description='CSV elétrico de cabeçalhos explícitos'}
const keys=Object.keys(fields);const hRows=state.harmonics.filter(r=>Object.hasOwn(harmonics,r.order));if(!keys.length&&!hRows.length)return finish('Nenhum campo elétrico ou harmônica válida foi reconhecido. Nenhuma medição foi alterada.');
// Never mix an earlier electrical measurement or harmonic table with a replacement file.
if(keys.length){['powerMeasured','pfMeasured','voltageOutMeasured','currentOutMeasured','inputCurrentMeasured','comparisonThd'].forEach(k=>sample[k]='');state.harmonics.forEach(r=>r.values[sample.id]='');keys.forEach(k=>setSampleField(sample,k,fields[k],3,true))}else if(hRows.length){state.harmonics.forEach(r=>r.values[sample.id]='')}
for(const r of hRows)r.values[sample.id]=fmtFlex(harmonics[r.order],2);save();if(!skipRender)renderAll();return finish(description+'\nAmostra '+sample.id+' — '+keys.length+' campo(s) elétrico(s), '+hRows.length+' ordem(ns) de harmônicas de corrente.\nPotência de entrada: '+(fields.powerMeasured??'não encontrada')+' W; FP: '+(fields.pfMeasured??'não encontrado')+'.'+(!hRows.length?'\nHarmônicas não identificadas: nenhuma harmônica foi inferida.':'')+(!keys.length?'\nSomente harmônicas foram importadas; medições elétricas preservadas.':'')+'\nAs outras amostras não foram alteradas. Confira os resultados antes da emissão.')}
function iesNumbersAfterTilt(text){const lines=String(text||'').split(/\r?\n/);let i=lines.findIndex(l=>/^\s*TILT\s*=\s*/i.test(l));if(i<0)return[];let start=i+1;if(/include/i.test(lines[i])){while(start<lines.length&&!/^\s*TILT\s*=\s*/i.test(lines[start]))start++;start++}const body=lines.slice(start).join(' ');return (body.match(/[-+]?\d+(?:[\.,]\d+)?(?:[eE][-+]?\d+)?/g)||[]).map(v=>Number(String(v).replace(',','.'))).filter(Number.isFinite)}
function parseIes(text){const nums=iesNumbersAfterTilt(text);if(nums.length<13)throw new Error('Não encontrei a seção numérica após TILT=.');let i=0;const lampCount=nums[i++],lumensPerLamp=nums[i++],candelaMultiplier=nums[i++],nVert=Math.round(nums[i++]),nHorz=Math.round(nums[i++]),photometricType=nums[i++],units=nums[i++],width=nums[i++],length=nums[i++],height=nums[i++],ballastFactor=nums[i++],future=nums[i++],inputWatts=nums[i++];const vAngles=nums.slice(i,i+nVert);i+=nVert;const hAngles=nums.slice(i,i+nHorz);i+=nHorz;const raw=nums.slice(i,i+nVert*nHorz).map(v=>v*candelaMultiplier);const planes=[];for(let h=0;h<nHorz;h++)planes.push(raw.slice(h*nVert,(h+1)*nVert));const labels={};String(text||'').split(/\r?\n/).forEach(l=>{const m=l.match(/^\s*\[([^\]]+)\]\s*(.*)$/);if(m)labels[m[1].toUpperCase()]=m[2].trim()});return{lampCount,lumensPerLamp,candelaMultiplier,nVert,nHorz,photometricType,units,width,length,height,ballastFactor,future,inputWatts,vAngles,hAngles,planes,labels}}
function integrateIesLumens(ies){const deg=Math.PI/180;const trap=(x1,x2,y1,y2)=>0.5*(y1+y2)*(x2-x1);if(!ies.planes.length||!ies.vAngles.length)return null;if(ies.nHorz<=1){let integral=0;const c=ies.planes[0];for(let i=0;i<ies.vAngles.length-1;i++){const t1=ies.vAngles[i]*deg,t2=ies.vAngles[i+1]*deg;integral+=trap(t1,t2,c[i]*Math.sin(t1),c[i+1]*Math.sin(t2))}return 2*Math.PI*integral}let total=0;for(let h=0;h<ies.nHorz;h++){const h1=ies.hAngles[h]*deg;const h2=(h===ies.nHorz-1?360:ies.hAngles[h+1])*deg;const p1=ies.planes[h],p2=ies.planes[(h+1)%ies.nHorz];for(let v=0;v<ies.nVert-1;v++){const t1=ies.vAngles[v]*deg,t2=ies.vAngles[v+1]*deg;const c1=(p1[v]+p2[v])/2,c2=(p1[v+1]+p2[v+1])/2;total+=trap(t1,t2,c1*Math.sin(t1),c2*Math.sin(t2))*(h2-h1)}}return total}
function nearestPlaneIndex(ies,target){let best=0,bestDiff=1e9;(ies.hAngles||[]).forEach((a,i)=>{let d=Math.abs(a-target);d=Math.min(d,Math.abs(a-target-360),Math.abs(a-target+360));if(d<bestDiff){best=i;bestDiff=d}});return best}
function interpolatePlaneValueAtGamma(plane,vAngles,gamma){
  if(!Array.isArray(plane)||!Array.isArray(vAngles)||!plane.length||!vAngles.length||!Number.isFinite(gamma))return 0;
  if(gamma<=vAngles[0])return Number(plane[0])||0;
  for(let i=0;i<vAngles.length-1;i++){
    const g1=Number(vAngles[i]),g2=Number(vAngles[i+1]);
    const c1=Number(plane[i])||0,c2=Number(plane[i+1])||0;
    if(gamma===g1)return c1;
    if(gamma>=g1&&gamma<=g2){
      if(g2===g1)return c1;
      const t=(gamma-g1)/(g2-g1);
      return c1+(c2-c1)*t;
    }
  }
  return Number(plane[plane.length-1])||0;
}
function polarXY(cx,cy,r,deg){const t=deg*Math.PI/180;return{x:cx+r*Math.sin(t),y:cy+r*Math.cos(t)}}
function planeHalfBeamAngle(vals,angles){if(!vals||!vals.length||!angles||!angles.length)return null;const max=Math.max(...vals,0);if(!(max>0))return null;const thr=max*0.5;let peak=vals.indexOf(max);if(peak<0)peak=0;for(let i=peak;i<vals.length-1;i++){const a1=angles[i],a2=angles[i+1],v1=vals[i],v2=vals[i+1];if(v1>=thr&&v2<=thr){if(v1===v2)return a2;const t=(thr-v1)/(v2-v1);return a1+(a2-a1)*t}}for(let i=vals.length-1;i>=0;i--){if(vals[i]>=thr)return angles[i]}return null}
function averageBeamAngle50(ies,pairs){const widths=pairs.map(pair=>{const right=ies.planes[nearestPlaneIndex(ies,pair[0])]||[];const left=ies.planes[nearestPlaneIndex(ies,pair[1])]||[];const aR=planeHalfBeamAngle(right,ies.vAngles);const aL=planeHalfBeamAngle(left,ies.vAngles);return aR!==null&&aL!==null?aR+aL:null}).filter(v=>v!==null&&Number.isFinite(v));if(!widths.length)return null;return widths.reduce((a,b)=>a+b,0)/widths.length}
function buildIntensityDiagram(ies,cx,cy,plotR,maxCd){const pairs=[[0,180],[30,210],[60,240],[90,270]];const colors=['#d61f2c','#3cb043','#1565ff','#31bcd7'];const legend=[];const angleLabels=[[-150,'-150'],[-120,'-120'],[-90,'-90'],[-60,'-60'],[-30,'-30'],[0,'0'],[30,'30'],[60,'60'],[90,'90'],[120,'120'],[150,'150'],[180,'-/+180']];const rings=[];for(let i=1;i<=5;i++){const rr=plotR*i/5;rings.push(`<circle cx="${cx}" cy="${cy}" r="${rr.toFixed(1)}" fill="none" stroke="#a9a9a9" stroke-width="1"/>`)}const spokes=[];for(let a=0;a<=345;a+=15){const p=polarXY(cx,cy,plotR,a);spokes.push(`<line x1="${cx}" y1="${cy}" x2="${p.x.toFixed(1)}" y2="${p.y.toFixed(1)}" stroke="#a9a9a9" stroke-width="1"/>`)}const labels=angleLabels.map(([ang,lab])=>{const polarAng=ang<0?360+ang:ang;const p=polarXY(cx,cy,plotR+18,polarAng);return `<text x="${p.x.toFixed(1)}" y="${(p.y+4).toFixed(1)}" font-family="Arial" font-size="12" text-anchor="middle">${lab}</text>`}).join('');const curvePaths=pairs.map((pair,idx)=>{const rightIdx=nearestPlaneIndex(ies,pair[0]),leftIdx=nearestPlaneIndex(ies,pair[1]);const right=ies.planes[rightIdx]||[],left=ies.planes[leftIdx]||[];const leftPts=[];for(let i=ies.vAngles.length-1;i>=0;i--){const g=Math.max(0,Math.min(180,ies.vAngles[i]||0));const val=left[i]||0;const r=plotR*(val/maxCd);const p=polarXY(cx,cy,r,360-g);leftPts.push(`${p.x.toFixed(1)},${p.y.toFixed(1)}`)}const rightPts=[];for(let i=0;i<ies.vAngles.length;i++){const g=Math.max(0,Math.min(180,ies.vAngles[i]||0));const val=right[i]||0;const r=plotR*(val/maxCd);const p=polarXY(cx,cy,r,g);rightPts.push(`${p.x.toFixed(1)},${p.y.toFixed(1)}`)}const planeMax=Math.max(...right,...left,0);legend.push(`<tspan x="${cx+plotR-48}" dy="${idx===0?0:16}" fill="${colors[idx]}">──</tspan><tspan dx="6" fill="#000">C${pair[0]}/C${pair[1]} ${fmtFlex(planeMax,1)}</tspan>`);return `<polyline points="${leftPts.concat(rightPts).join(' ')}" fill="none" stroke="${colors[idx]}" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"/>`}).join('');const ringLabels=[];for(let i=1;i<=5;i++){const rr=plotR*i/5;const val=maxCd*i/5;ringLabels.push(`<text x="${(cx+10).toFixed(1)}" y="${(cy+rr+4).toFixed(1)}" font-family="Arial" font-size="11">${fmtFlex(val,0)}</text>`)}const avgBeam=averageBeamAngle50(ies,pairs);return `<g><text x="${cx}" y="36" font-family="Courier New,monospace" font-size="12" text-anchor="middle">INTENSITY DISTRIBUTION DIAGRAM</text><text x="${cx}" y="52" font-family="Courier New,monospace" font-size="12" text-anchor="middle">IN C PLANS</text>${rings.join('')}${spokes.join('')}${labels}${ringLabels.join('')}${curvePaths}<text x="${cx+plotR-54}" y="${cy+plotR-46}" font-family="Courier New,monospace" font-size="11">UNIT: cd</text><text x="${cx+plotR-60}" y="${cy+plotR-30}" font-family="Arial" font-size="11">${legend.join('')}</text><text x="${cx}" y="${cy+plotR+24}" font-family="Courier New,monospace" font-size="12" text-anchor="middle">AVERAGE BEAM ANGLE (50%): ${avgBeam!==null?fmtFlex(avgBeam,1):'--'} DEG</text></g>`}
function buildConeDiagram(ies,cx,cy,plotR,maxCd){
  const all=[];
  (ies.planes||[]).forEach((plane,pi)=>{(plane||[]).forEach((cd,vi)=>{if(Number.isFinite(cd))all.push({cd,h:ies.hAngles[pi]||0,gamma:ies.vAngles[vi]||0,plane:pi,vIndex:vi})})});
  if(!all.length)return'';
  const global=all.reduce((best,p)=>p.cd>best.cd?p:best,all[0]);
  const coneGamma=Number(global.gamma)||0;
  const coneByPlane=(ies.hAngles||[]).map((ang,i)=>{
    const plane=ies.planes[i]||[];
    const value=Math.max(0,interpolatePlaneValueAtGamma(plane,ies.vAngles||[],coneGamma));
    return {angle:ang,value,gamma:coneGamma};
  });
  if(!coneByPlane.length)return'';
  const rings=[];for(let i=1;i<=5;i++){const rr=plotR*i/5;rings.push(`<circle cx="${cx}" cy="${cy}" r="${rr.toFixed(1)}" fill="none" stroke="#a9a9a9" stroke-width="1"/>`)}
  const spokes=[];for(let a=0;a<360;a+=15){const p=polarXY(cx,cy,plotR,a);spokes.push(`<line x1="${cx}" y1="${cy}" x2="${p.x.toFixed(1)}" y2="${p.y.toFixed(1)}" stroke="#a9a9a9" stroke-width="1"/>`)}
  const labels=[];for(let a=0;a<360;a+=30){const p=polarXY(cx,cy,plotR+18,a);labels.push(`<text x="${p.x.toFixed(1)}" y="${(p.y+4).toFixed(1)}" font-family="Arial" font-size="12" text-anchor="middle">C${a}</text>`)}
  const pts=coneByPlane.map(p=>{const r=plotR*(p.value/maxCd);const q=polarXY(cx,cy,r,p.angle);return `${q.x.toFixed(1)},${q.y.toFixed(1)}`});
  if(coneByPlane.length>1)pts.push(pts[0]);
  const curve=`<polyline points="${pts.join(' ')}" fill="none" stroke="#d61f2c" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"/>`;
  const ringLabels=[];for(let i=1;i<=5;i++){const rr=plotR*i/5;const val=maxCd*i/5;ringLabels.push(`<text x="${(cx+10).toFixed(1)}" y="${(cy+rr+4).toFixed(1)}" font-family="Arial" font-size="11">${fmtFlex(val,0)}</text>`)}
  return `<g><text x="${cx}" y="36" font-family="Courier New,monospace" font-size="12" text-anchor="middle">MAX INTENSITY CONE SURFACE</text><text x="${cx}" y="52" font-family="Courier New,monospace" font-size="12" text-anchor="middle">DISTRIBUTION DIAGRAM</text>${rings.join('')}${spokes.join('')}${labels.join('')}${ringLabels.join('')}${curve}<text x="${cx}" y="${cy+plotR+18}" font-family="Courier New,monospace" font-size="12" text-anchor="middle">Max @ γ = ${fmtFlex(coneGamma,1)} DEG</text><text x="${cx-118}" y="${cy+plotR+36}" font-family="Courier New,monospace" font-size="11" text-anchor="middle">HOUSE SIDE</text><text x="${cx+118}" y="${cy+plotR+36}" font-family="Courier New,monospace" font-size="11" text-anchor="middle">STREET SIDE</text></g>`}

function maxPointWhere(all,predicate){const pts=all.filter(predicate);if(!pts.length)return null;return pts.reduce((best,p)=>p.cd>best.cd?p:best,pts[0])}
function metricFromPoint(point,lumens){if(!point||!(lumens>0))return{point:null,cd:null,pct:null,cdKlm:null};return{point,cd:point.cd,pct:point.cd/lumens*100,cdKlm:point.cd/(lumens/1000)}}
function normalizeClassName(v){return String(v||'').toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'').replace(/[^a-z0-9]+/g,' ').trim()}
function classifyIesLightingDistribution(ies,integratedLumens){
  const all=[];
  (ies.planes||[]).forEach((plane,pi)=>{(plane||[]).forEach((cd,vi)=>{if(Number.isFinite(cd))all.push({cd,h:ies.hAngles[pi]||0,gamma:ies.vAngles[vi]||0,plane:pi,vIndex:vi})})});
  if(!all.length)return null;
  const maxPoint=all.reduce((best,p)=>p.cd>best.cd?p:best,all[0]);
  const gammaRad=maxPoint.gamma*Math.PI/180;
  const hRad=maxPoint.h*Math.PI/180;
  const throwRatio=Math.tan(gammaRad);
  const lateralRatio=Math.abs(throwRatio*Math.sin(hRad));
  let longitudinalClass='';
  if(Number.isFinite(throwRatio)){
    if(throwRatio<2.25)longitudinalClass='Curta';
    else if(throwRatio<=3.75)longitudinalClass='Média';
    else longitudinalClass='Longa';
  }
  let typeClass='';
  if(Number.isFinite(lateralRatio)){
    if(lateralRatio<=1.0)typeClass='Tipo I';
    else if(lateralRatio<=2.75)typeClass='Tipo II';
    else if(lateralRatio<=3.75)typeClass='Tipo III';
    else typeClass='Tipo IV';
  }
  const pairedDiffs=[];
  for(let target=0;target<180;target+=30){
    const a=ies.planes[nearestPlaneIndex(ies,target)]||[];
    const b=ies.planes[nearestPlaneIndex(ies,target+180)]||[];
    const ma=Math.max(...a,0),mb=Math.max(...b,0);
    if(ma>0&&mb>0)pairedDiffs.push(Math.abs(ma-mb)/Math.max(ma,mb));
  }
  const avgPairDiff=pairedDiffs.length?pairedDiffs.reduce((a,b)=>a+b,0)/pairedDiffs.length:null;
  if(avgPairDiff!==null&&avgPairDiff<0.12&&lateralRatio<1.0)typeClass='Tipo V';

  const declaredLumens=(ies.lampCount>0&&ies.lumensPerLamp>0)?ies.lampCount*ies.lumensPerLamp:null;
  const lumens=declaredLumens||(integratedLumens||null);
  const maxGamma=ies.vAngles&&ies.vAngles.length?Math.max(...ies.vAngles):null;
  const has80to90=all.some(p=>p.gamma>=80&&p.gamma<=90);
  const hasAbove90=all.some(p=>p.gamma>90);

  // Critério regulatório do item 4.2.11: acima de 80° até 90° e acima de 90°.
  // A decisão inclui exatamente 80° de forma conservadora e alinhada à apresentação Max.At80 do GO-2000/LABELO.
  const zone80to90=metricFromPoint(maxPointWhere(all,p=>p.gamma>=80&&p.gamma<=90),lumens);
  // Métrica adicional com leitura literal estrita (>80°), mantida apenas para rastreabilidade.
  const zone80Strict=metricFromPoint(maxPointWhere(all,p=>p.gamma>80&&p.gamma<=90),lumens);
  const above90=metricFromPoint(maxPointWhere(all,p=>p.gamma>90),lumens);

  let controlClass='Não avaliável',controlConformity='NA',controlReason='Cobertura angular ou fluxo insuficiente para avaliar o item 4.2.11.';
  const epsPct=1e-9;
  if(lumens>0&&has80to90&&hasAbove90&&zone80to90.pct!==null&&above90.pct!==null){
    if(above90.pct<=epsPct&&zone80to90.pct<=10){
      controlClass='Totalmente limitada';controlConformity='C';controlReason='Atende: acima de 90° = 0% e faixa de 80° a 90° ≤ 10%.';
    }else if(above90.pct<=2.5&&zone80to90.pct<=10){
      controlClass='Limitada';controlConformity='C';controlReason='Atende: acima de 90° ≤ 2,5% e faixa de 80° a 90° ≤ 10%.';
    }else{
      controlClass='Fora das categorias aceitas pela Portaria 62/2022';controlConformity='NC';controlReason='Não atende aos limites de Totalmente limitada ou Limitada exigidos para luminárias LED no item 4.2.11.';
    }
  }

  // Diagnóstico separado: reproduz a hipótese legada observada no GO-2000 para distribuição Curta.
  // NÃO é usado na decisão de conformidade. Para Curta, usa LTV = 3,75 H; o primeiro ponto medido acima da LTV
  // é selecionado automaticamente a partir da resolução angular do IES.
  let legacy=null;
  if(longitudinalClass==='Curta'&&lumens>0){
    const ltvRatio=3.75;
    const limitAngle=Math.atan(ltvRatio)*180/Math.PI;
    const firstMeasuredGamma=(ies.vAngles||[]).filter(g=>g>limitAngle).sort((a,b)=>a-b)[0];
    if(firstMeasuredGamma!==undefined){
      const legacyPoint=maxPointWhere(all,p=>p.gamma>=firstMeasuredGamma);
      const lm=metricFromPoint(legacyPoint,lumens);
      const legacyClass=lm.pct===null?'':(lm.pct<=10?'Limited':lm.pct<=30?'Semi limited':'Non limited');
      legacy={ltvRatio,limitAngle,firstMeasuredGamma,point:legacyPoint,pct:lm.pct,cdKlm:lm.cdKlm,legacyClass};
    }
  }

  return{typeClass,longitudinalClass,controlClass,controlConformity,controlReason,maxPoint,throwRatio,lateralRatio,lumens,declaredLumens,integratedLumens,maxGamma,zone80to90,zone80Strict,above90,legacy,avgPairDiff};
}
function go2000ComparisonHtml(v){
  if(!v||!v.available)return'';
  const reportedClass=String(state.manual.go2000ReportedClass||'').trim();
  const reportedPct=num(state.manual.go2000ReportedPercent);
  const legacy=v.legacy;
  let msgs=[];
  if(reportedPct!==null&&legacy&&legacy.pct!==null){
    const diff=Math.abs(reportedPct-legacy.pct);
    msgs.push(`Percentual GO-2000 informado: ${fmtFlex(reportedPct,2)}%; hipótese LTV calculada: ${fmtFlex(legacy.pct,2)}%; diferença: ${fmtFlex(diff,2)} p.p. ${diff<=0.3?'(forte compatibilidade com a hipótese legada)':''}.`)
  }
  if(reportedClass){
    const rep=normalizeClassName(reportedClass),calc=normalizeClassName(v.controlClass);
    if(rep&&calc&&!rep.includes(calc)&&!calc.includes(rep))msgs.push(`Divergência de classificação: GO-2000 = ${reportedClass}; cálculo Portaria 62 = ${v.controlClass}.`)
  }
  return msgs.length?`<div class=\"validator-alert warn\"><b>Comparação com o GO-2000:</b> ${msgs.map(esc).join(' ')}</div>`:'';
}
function iesValidationPanel(v){
  v=v||{};
  if(!v.available)return '<div class="calc-box">Importe um arquivo .IES para executar a validação independente do CDL.</div>';
  const z=v.zone80to90||{},zs=v.zone80Strict||{},a=v.above90||{},leg=v.legacy;
  const status=v.controlConformity==='C'?'ok':v.controlConformity==='NC'?'bad':'warn';
  const pointTxt=m=>m&&m.point?`${fmtFlex(m.cd,2)} cd em C${fmtFlex(m.point.h,1)}° / γ${fmtFlex(m.point.gamma,1)}°`:'n/c';
  const legacyTxt=leg?`LTV 3,75H → γ limite ${fmtFlex(leg.limitAngle,2)}°; primeiro passo ${fmtFlex(leg.firstMeasuredGamma,1)}°; máx. ${fmtFlex(leg.point.cd,1)} cd em C${fmtFlex(leg.point.h,1)}° / γ${fmtFlex(leg.point.gamma,1)}° → ${fmtFlex(leg.pct,2)}% (${leg.legacyClass}).`:'Não calculado para esta distribuição.';
  return `<div class="validator-box"><h4>Resultado do validador</h4><div class="validator-grid"><div class="validator-metric"><strong>Fluxo de referência</strong>${fmtFlex(v.lumens,1)} lm<br><span class="mini-note">${v.declaredLumens?'informado no IES':'estimado por integração'}</span></div><div class="validator-metric"><strong>80° a 90° — decisão</strong>${pointTxt(z)}<br>${z.pct!==null?fmtFlex(z.pct,2)+'% / '+fmtFlex(z.cdKlm,2)+' cd/klm':'n/c'}<br><span class="mini-note">limite: ≤10%; inclui γ=80° de forma conservadora</span></div><div class="validator-metric"><strong>&gt;90°</strong>${pointTxt(a)}<br>${a.pct!==null?fmtFlex(a.pct,2)+'% / '+fmtFlex(a.cdKlm,2)+' cd/klm':'n/c'}<br><span class="mini-note">Limitada: ≤2,5%; Totalmente limitada: 0%</span></div><div class="validator-metric"><strong>Leitura literal &gt;80°</strong>${pointTxt(zs)}<br>${zs.pct!==null?fmtFlex(zs.pct,2)+'% / '+fmtFlex(zs.cdKlm,2)+' cd/klm':'n/c'}<br><span class="mini-note">rastreabilidade; a decisão usa a faixa conservadora incluindo 80°</span></div><div class="validator-metric"><strong>Classificação calculada</strong>${esc(v.controlClass)}<br><span class="${statusClass(v.controlConformity)}">${esc(v.controlConformity)}</span></div><div class="validator-metric"><strong>Diagnóstico GO-2000/LTV</strong>${esc(legacyTxt)}<br><span class="mini-note">diagnóstico; não entra na decisão de conformidade</span></div></div><div class="validator-alert ${status}"><b>Decisão:</b> ${esc(v.controlReason||'')}</div></div>`;
}
function cdlValidationReport(v){
  if(!v||!v.available)return `<table class="report-table"><tr><th>Parâmetros</th><th>Classe</th></tr><tr><td class="left">Controle de distribuição de intensidade luminosa</td><td>${esc(state.manual.lightControlText||state.manual.distributionControl)}</td></tr><tr><th>Resultado</th><td class="${statusClass(state.manual.lightControl)}">${esc(state.manual.lightControl||'NA')}</td></tr></table>`;
  const z=v.zone80to90||{},a=v.above90||{};
  const ptxt=m=>m&&m.point?`${fmtFlex(m.cd,2)} cd — C${fmtFlex(m.point.h,1)}° / γ${fmtFlex(m.point.gamma,1)}°`:'';
  const diag=(state.manual.includeGo2000Diagnostic==='Sim'&&v.legacy)?`<div class="calc-box"><b>Diagnóstico interno da rotina GO-2000 (não utilizado na decisão):</b> hipótese LTV para distribuição Curta = 3,75H; γ limite ${fmtFlex(v.legacy.limitAngle,2)}°; primeiro ponto medido acima do limite ${fmtFlex(v.legacy.firstMeasuredGamma,1)}°; intensidade máxima ${fmtFlex(v.legacy.point.cd,1)} cd em C${fmtFlex(v.legacy.point.h,1)}° / γ${fmtFlex(v.legacy.point.gamma,1)}°; relação com o fluxo ${fmtFlex(v.legacy.pct,2)}%, correspondente a “${esc(v.legacy.legacyClass)}” na hipótese legada. Este cálculo é apresentado apenas para rastrear a divergência do software do goniofotômetro.</div>`:'';
  return `<table class="report-table"><tr><th>Parâmetro calculado a partir do IES</th><th>Resultado</th><th>Critério</th></tr><tr><td class="left">Fluxo de referência</td><td>${fmtFlex(v.lumens,1)} lm</td><td>${v.declaredLumens?'Fluxo informado no IES':'Fluxo integrado da matriz'}</td></tr><tr><td class="left">Máxima intensidade de 80° a 90° (incluindo 80°)</td><td>${ptxt(z)}<br><b>${z.pct!==null?fmtFlex(z.pct,2)+'%':''}</b></td><td>≤ 10%</td></tr><tr><td class="left">Máxima intensidade acima de 90°</td><td>${ptxt(a)}<br><b>${a.pct!==null?fmtFlex(a.pct,2)+'%':''}</b></td><td>Limitada: ≤ 2,5%<br>Totalmente limitada: 0%</td></tr><tr><th>Classificação CDL</th><td colspan="2"><b>${esc(v.controlClass)}</b></td></tr><tr><th>Resultado do item 4.2.11</th><td colspan="2" class="${statusClass(v.controlConformity)}">${esc(v.controlConformity)}</td></tr></table>${diag}`;
}
function iesCurveSvg(ies){const flat=(ies.planes||[]).flat().filter(v=>Number.isFinite(v)&&v>=0);const max=Math.max(...flat,1);const width=980,height=620,leftCx=255,rightCx=725,cy=300,plotR=165;const intensity=buildIntensityDiagram(ies,leftCx,cy,plotR,max);const cone=buildConeDiagram(ies,rightCx,cy,plotR,max);const manu=(ies.labels.MANUFAC||ies.labels.MANUFACTURER||'').trim();const model=(ies.labels.LUMINAIRE||'').trim();const title=`${manu?manu+' - ':''}${model||'Curva CDL'}`;const svg=`<svg xmlns="http://www.w3.org/2000/svg" width="${width}" height="${height}" viewBox="0 0 ${width} ${height}"><rect width="100%" height="100%" fill="white"/><rect x="15" y="15" width="450" height="585" fill="none" stroke="#222" stroke-width="1"/><rect x="515" y="15" width="450" height="585" fill="none" stroke="#222" stroke-width="1"/>${intensity}${cone}<text x="${width/2}" y="590" font-family="Arial" font-size="11" text-anchor="middle">${title} | Máx. global: ${fmtFlex(max,0)} cd | Planos horizontais: ${ies.nHorz}</text></svg>`;return 'data:image/svg+xml;charset=utf-8,'+encodeURIComponent(svg)}
function applyIesText(text,skipRender=false){
  if(!text||!text.trim()){setImportStatus('Nenhum IES para aplicar.');return 'Nenhum IES para aplicar.'}
  let ies;
  try{ies=parseIes(text)}catch(err){const msg='Erro no IES: '+err.message;setImportStatus(msg);return msg}
  const integrated=integrateIesLumens(ies);
  const declaredLumens=ies.lumensPerLamp>0?ies.lampCount*ies.lumensPerLamp:null;
  const targetIdx=getImportTargetIndex('ies');
  if(targetIdx<0){const msg='Todas as amostras já possuem IES. Selecione explicitamente a amostra destino para substituir seu IES.';setImportStatus(msg);return msg}
  const s=state.samples[targetIdx];
  let changed=0,notes=[];
  if(s){
    s.photoPowerMeasured=Number.isFinite(ies.inputWatts)&&ies.inputWatts>0?String(ies.inputWatts).replace('.',','):'';
    if(s.photoPowerMeasured){changed++;notes.push('potência fotométrica do IES '+s.photoPowerMeasured+' W')}else notes.push('IES sem potência positiva válida; eficiência não calculada para esta amostra');
    if(declaredLumens&&Number.isFinite(declaredLumens)){s.flux=String(Math.round(declaredLumens*10)/10).replace('.',',');changed++;notes.push('fluxo do IES '+fmtFlex(declaredLumens,1)+' lm')}
    else if(integrated&&Number.isFinite(integrated)){s.flux=String(Math.round(integrated*10)/10).replace('.',',');changed++;notes.push('fluxo estimado por integração '+fmtFlex(integrated,1)+' lm')}
  }
  const classification=classifyIesLightingDistribution(ies,integrated);
  if(classification){
    s.iesResultJson=JSON.stringify({available:true,...classification});
    s.distType=classification.typeClass||'';s.distLong=classification.longitudinalClass||'';
    changed+=3;notes.push('Tipo e longitudinal estimados; confira pela NBR 5101. CDL: '+classification.controlClass);
  }else{s.iesResultJson='';s.distType='';s.distLong=''}
  // O IES não gera nem substitui a imagem oficial anexada pelo usuário.
  if(!s.iesCurveCaption)s.iesCurveCaption='Curva de distribuição luminosa — Amostra '+s.id;
  const manu=ies.labels.MANUFAC||ies.labels.MANUFACTURER||'';
  const model=ies.labels.LUMINAIRE||'';
  const lumTxt=declaredLumens?fmtFlex(declaredLumens,1)+' lm informado no IES':(integrated?fmtFlex(integrated,1)+' lm estimados por integração':'fluxo não disponível');
  let classTxt='';
  if(classification){
    const z=classification.zone80to90||{},zs=classification.zone80Strict||{},a=classification.above90||{};
    classTxt=` Classificação independente pelo IES: ${classification.typeClass||'não definida'} / ${classification.longitudinalClass||'não definida'} / ${classification.controlClass||'não definida'} (${classification.controlConformity||'NA'}). Máxima intensidade: ${fmtFlex(classification.maxPoint.cd,1)} cd em C${fmtFlex(classification.maxPoint.h,1)} / γ ${fmtFlex(classification.maxPoint.gamma,1)}°. Faixa 80° a 90° (decisão conservadora, incluindo 80°): ${z.pct!==null?fmtFlex(z.pct,2)+'% ('+fmtFlex(z.cdKlm,2)+' cd/klm)':'não calculado'}; >90°: ${a.pct!==null?fmtFlex(a.pct,2)+'% ('+fmtFlex(a.cdKlm,2)+' cd/klm)':'não calculado'}. Leitura literal >80° até 90°: ${zs.pct!==null?fmtFlex(zs.pct,2)+'%':'não calculado'}.`;
    if(classification.legacy)classTxt+=` Diagnóstico GO-2000/LTV (não usado na decisão): γ limite ${fmtFlex(classification.legacy.limitAngle,2)}°, primeiro passo ${fmtFlex(classification.legacy.firstMeasuredGamma,1)}°, ${fmtFlex(classification.legacy.pct,2)}% (${classification.legacy.legacyClass}).`;
  }
  s.iesCurveText=`Arquivo IES importado. Fabricante: ${manu||'não informado'}. Modelo/luminária: ${model||'não informado'}. Planos horizontais: ${ies.nHorz}; ângulos verticais: ${ies.nVert}; fluxo: ${lumTxt}.${classTxt}`;
  save();
  if(!skipRender)renderAll();
  const classMsg=classification?`\nClassificação independente: ${classification.typeClass||'-'} / ${classification.longitudinalClass||'-'} / ${classification.controlClass||'-'} — ${classification.controlConformity||'NA'}.\nCDL: 80° a 90° ${classification.zone80to90.pct!==null?fmtFlex(classification.zone80to90.pct,2)+'%':'n/c'}; >90° ${classification.above90.pct!==null?fmtFlex(classification.above90.pct,2)+'%':'n/c'}.`+(classification.legacy?`\nDiagnóstico GO-2000/LTV: ${fmtFlex(classification.legacy.pct,2)}% (${classification.legacy.legacyClass}); não usado na decisão.`:''):'';
  const msg='IES aplicado na amostra '+(s?s.id:'')+': curva CDL gerada e '+changed+' campo(s) fotométrico(s) preenchido(s). Nenhum dado elétrico foi alterado.\n'+(notes.length?notes.join('; '):'Nenhum campo numérico novo preenchido.')+classMsg+'\nConferência: integração da matriz de candelas = '+(integrated?fmtFlex(integrated,1)+' lm':'não calculada')+'.\n\nA decisão do item 4.2.11 é calculada diretamente da matriz fotométrica do IES; a fronteira de 80° é incluída de forma conservadora e a leitura literal >80° permanece visível para rastreabilidade. A hipótese legada do GO-2000 é exibida apenas como diagnóstico.';
  setImportStatus(msg);
  return msg;
}
function numbersFromText(txt){return (txt.match(/[-+]?\d{1,4}(?:[\.,]\d+)?/g)||[]).map(num).filter(v=>v!==null)}
function findValuesByKeywords(text,keywords,filter,maxCount){const normalized=text.replace(/\s+/g,' ');let vals=[];keywords.forEach(k=>{const re=new RegExp('(?:'+k+')[^0-9+-]{0,80}([-+]?\\d{1,6}(?:[\\.,]\\d+)?)','ig');let m;while((m=re.exec(normalized))&&vals.length<maxCount){const v=num(m[1]);if(v!==null&&(!filter||filter(v)))vals.push(v)}});return vals.slice(0,maxCount)}
function fillList(samplesField,vals){let changed=0;vals.slice(0,state.samples.length).forEach((v,i)=>{if(v!==null&&v!==undefined){state.samples[i][samplesField]=fmtFlex(v,2);changed++}});return changed}
function parseTableRowsForHarmonics(text){let changed=0;const lines=text.split(/\n|\r|(?<=\d)\s{3,}/);lines.forEach(line=>{const vals=(line.match(/[-+]?\d{1,3}(?:[\.,]\d+)?/g)||[]).map(num).filter(v=>v!==null);if(vals.length>=2){const order=Math.round(vals[0]);const row=state.harmonics.find(r=>r.order===order);if(row){for(let i=0;i<state.samples.length&&i+2<vals.length;i++){const val=vals[i+2];if(val>=0&&val<=100){row.values[state.samples[i].id]=fmtFlex(val,2);changed++}}}}});return changed}
function applyImportedText(kind,text,skipRender=false){if(kind==='electric'&&looksLikeIes(text)){const msg='Arquivo IES fotométrico: use a importação IES. Nenhuma medição elétrica foi alterada.';setImportStatus(msg);return msg}if(!text||!text.trim()){setImportStatus('Nenhum texto para aplicar.');return 'Nenhum texto para aplicar.'}let log=[];const q=state.samples.length;if(kind==='photo'){
  const flux=findValuesByKeywords(text,['fluxo luminoso','luminous flux','flux\\s*\\(?lm\\)?','total flux'],v=>v>100&&v<300000,q);
  const cct=findValuesByKeywords(text,['tcc','cct','temperatura de cor correlata','correlated color temperature'],v=>v>1500&&v<10000,q);
  const cri=findValuesByKeywords(text,['irc','cri','ra\\b','color rendering index'],v=>v>=0&&v<=100,q);
  log.push('Fotométrico: '+fillList('flux',flux)+' fluxo(s), '+fillList('cctMeasured',cct)+' TCC(s), '+fillList('criMeasured',cri)+' IRC(s).');
  log.push('Somente dados fotométricos foram aplicados. As medições elétricas foram preservadas.');
}else{
  const power=findValuesByKeywords(text,['pot[eê]ncia(?: total| medida| calculada)?','active power','power\\s*\\(?w\\)?'],v=>v>1&&v<2000,q);
  const pf=findValuesByKeywords(text,['fator de pot[eê]ncia','power factor','\\bpf\\b'],v=>v>=0&&v<=1.2,q);
  const vout=findValuesByKeywords(text,['tens[aã]o de sa[ií]da','output voltage','vout'],v=>v>1&&v<1000,q);
  const cout=findValuesByKeywords(text,['corrente de sa[ií]da','output current','iout'],v=>v>0&&v<50,q);
  const cin=findValuesByKeywords(text,['corrente de alimenta[cç][aã]o','corrente de entrada','input current','iin'],v=>v>0&&v<50,q);
  log.push('Elétrico: '+fillList('powerMeasured',power)+' potência(s), '+fillList('pfMeasured',pf)+' FP(s), '+fillList('voltageOutMeasured',vout)+' tensão(ões) de saída, '+fillList('currentOutMeasured',cout)+' corrente(s) de saída, '+fillList('inputCurrentMeasured',cin)+' corrente(s) de alimentação.');
  const h=parseTableRowsForHarmonics(text);if(h)log.push('Harmônicas: '+h+' célula(s) preenchida(s) por tentativa. Confira cuidadosamente a tabela.');
}
save();if(!skipRender)renderAll();const msg=log.join('\n')+'\n\nRevise os campos preenchidos antes de emitir o relatório, pois PDFs com tabelas quebradas podem deslocar valores.';setImportStatus(msg);return msg}

function resetApp(){if(confirm('Deseja restaurar o modelo inicial? Os dados atuais serão apagados.')){state=defaultState();save();renderAll()}}
function tccRange(T){T=num(T);if(T===null)return null;const exact=Object.keys(nominalCct).find(k=>Number(k)===Math.round(T));if(exact)return{min:nominalCct[exact][0],max:nominalCct[exact][1],label:'nominal'};if(T>=2800&&T<=5600){const d=1.1900e-8*Math.pow(T,3)-1.5434e-4*Math.pow(T,2)+0.7168*T-902.55;return{min:T-d,max:T+d,label:'flexível'}}return null}
function classifyEE(v){if(v===null)return'';if(v>=100)return'A';if(v>=90)return'B';if(v>=80)return'C';if(v>=70)return'D';return'Fora de classe'}
function statusFromBool(b,has){if(!has)return'NA';return b?'C':'NC'}
function allWithinPct(field,decl,maxDev){const reference=num(decl);if(reference===null||reference<=0)return 'P';let pending=false;for(const s of state.samples){const p=pct(s[field],decl);if(p===null){pending=true;continue}if(p<100-maxDev-1e-9||p>100+maxDev+1e-9)return 'NC'}return pending?'P':'C'}
function sampleIes(s){try{const v=JSON.parse(s.iesResultJson||'null');return v&&v.available===true?v:null}catch(e){return null}}
function validCurveImage(v){return typeof v==='string'&&/^data:image\/(?:png|jpeg|webp);base64,[A-Za-z0-9+/]+={0,2}$/.test(v)}
function loadSampleCurve(ev,i){
  const f=ev.target.files[0];ev.target.value='';if(!f)return;
  if(!['image/png','image/jpeg','image/webp'].includes(f.type)){alert('Selecione uma imagem PNG, JPG ou WebP.');return}
  const sample=state.samples[i];if(!sample)return;
  const r=new FileReader();r.onerror=()=>alert('Não foi possível ler a imagem.');
  r.onload=e=>{const url=String(e.target.result);if(!validCurveImage(url)){alert('Imagem inválida.');return}const img=new Image();img.onerror=()=>alert('Não foi possível abrir a imagem.');img.onload=()=>{if(!state.samples.includes(sample))return;commitTabChange(()=>{sample.iesCurveData=url;if(!sample.iesCurveCaption)sample.iesCurveCaption='Curva de distribuição luminosa — Amostra '+sample.id})};img.src=url};r.readAsDataURL(f)
}
function clearSampleCurve(i){if(state.samples[i])commitTabChange(()=>{state.samples[i].iesCurveData=''})}
function validDistType(x){return ['Tipo I','Tipo II','Tipo III'].includes(x)}
function validDistLong(x){return ['Curta','Média','Longa'].includes(x)}
function validCdl(x){return ['Totalmente limitada','Limitada'].includes(x)}
function compareCategory(measured,declared,valid){if(measured&&!valid(measured))return 'NC';if(declared&&!valid(declared))return 'NC';if(!measured||!declared)return 'P';return measured===declared?'C':'NC'}
function combinePhotoStatus(a,b){return a==='NC'||b==='NC'?'NC':a==='P'||b==='P'?'P':'C'}
function photoRows(){return state.samples.map(s=>{const v=sampleIes(s),type=s.distType||'',long=s.distLong||'',cdl=v&&v.controlConformity!=='NA'?v.controlClass:'';const typeResult=compareCategory(type,state.declared.distType,validDistType),longResult=compareCategory(long,state.declared.distLong,validDistLong);return {s,v,type,long,cdl,typeResult,longResult,distResult:combinePhotoStatus(typeResult,longResult),cdlResult:v?.controlConformity==='NC'?'NC':compareCategory(cdl,state.declared.cdlClass,validCdl)}})}
function majorityClass(values){
  const counts=new Map();values.filter(Boolean).forEach(x=>counts.set(x,(counts.get(x)||0)+1));
  const winner=[...counts].find(([x,n])=>n>values.length/2);
  return winner?{value:winner[0],reason:''}:{value:'',reason:values.some(v=>!v)?'Classificação consolidada ainda não determinada.':'Sem maioria de classificação entre as amostras.'};
}
function majorityDecision(statuses){
  const total=statuses.length, required=Math.floor(total/2)+1;
  const conforming=statuses.filter(x=>x==='C').length, nonconforming=statuses.filter(x=>x==='NC').length, pending=total-conforming-nonconforming;
  const status=conforming>=required?'C':conforming+pending<required?'NC':'P';
  const reason=status==='C'?'Maioria de atendimento atingida.':status==='NC'?'Maioria de atendimento não atingida e não pode mais ser alcançada com as amostras restantes.':'Ainda é possível atingir a maioria; faltam dados para decidir.';
  return {status,total,required,conforming,nonconforming,pending,reason};
}
function photoSummary(){
  const rows=photoRows();
  const distDecision=majorityDecision(rows.map(r=>r.distResult)),cdlDecision=majorityDecision(rows.map(r=>r.cdlResult));
  const d=majorityClass(rows.map(r=>r.type&&r.long&&validDistType(r.type)&&validDistLong(r.long)?r.type+' / '+r.long:''));
  const l=majorityClass(rows.map(r=>validCdl(r.cdl)?r.cdl:''));
  return {rows,dist:d,cdl:l,distDecision,cdlDecision,distStatus:distDecision.status,cdlStatus:cdlDecision.status};
}
function photoMajorityNote(d){return `<p><b>Atendimento à declaração:</b> ${d.conforming}/${d.total} (${fmtFlex(d.total?100*d.conforming/d.total:0,2)}%). Maioria necessária: ${d.required}/${d.total}. NC: ${d.nonconforming}; P: ${d.pending}. ${esc(d.reason)}${d.pending?' Há amostras com avaliação incompleta; resultado restrito aos dados disponíveis.':''}</p>`}
function statusCell(x){return `<td class="${statusClass(x)}">${esc(x)}</td>`}
function photoDistReport(){const p=photoSummary(),d=state.declared;return `<h2>14. Classificação das distribuições de intensidade luminosa (Item 4.2.10 da Portaria do Inmetro N° 62/2022)</h2><p>Elevação de instalação: 0°. Declarado pelo fabricante: <b>${esc(d.distType||'Não declarado')} / ${esc(d.distLong||'Não declarado')}</b>.</p><table class="report-table"><tr><th>Amostra</th><th>Tipo encontrado</th><th>Comparação Tipo</th><th>Longitudinal encontrada</th><th>Comparação longitudinal</th><th>Resultado</th></tr>${p.rows.map(r=>`<tr><td>${esc(r.s.id)}</td><td>${esc(r.type||'Não avaliado')}</td>${statusCell(r.typeResult)}<td>${esc(r.long||'Não avaliada')}</td>${statusCell(r.longResult)}${statusCell(r.distResult)}</tr>`).join('')}<tr><th colspan="3">Classificação consolidada</th><td colspan="2">${esc(p.dist.value||p.dist.reason)}</td>${statusCell(p.distStatus)}</tr></table>${photoMajorityNote(p.distDecision)}<p>Tipo e longitudinal são considerados em conjunto para a maioria, conforme RAC 6.1.1.4.2.3 e). A classificação calculada automaticamente deve ser conferida pelo responsável técnico segundo a ABNT NBR 5101:2012. ${p.rows.length!==3?'Quantidade diferente de três: consolidação informativa, não substitui a amostragem regulamentar.':''}</p>`}
function photoCdlReport(){const p=photoSummary();return `<h2>15. Controle da distribuição luminosa (Item 4.2.11 da Portaria do Inmetro N° 62/2022)</h2><p>Elevação: 0°. Categoria declarada: <b>${esc(state.declared.cdlClass||'Não declarada')}</b>.</p><table class="report-table"><tr><th>Amostra</th><th>Fluxo de referência (lm)</th><th>80° a 90° (%)</th><th>&gt;90° (%)</th><th>CDL encontrado</th><th>Limites RTQ</th><th>Comparação declarada</th></tr>${p.rows.map(r=>`<tr><td>${esc(r.s.id)}</td><td>${fmtFlex(r.v?.lumens,1)}</td><td>${fmtFlex(r.v?.zone80to90?.pct,2)}</td><td>${fmtFlex(r.v?.above90?.pct,2)}</td><td>${esc(r.cdl||'Não avaliado')}</td>${statusCell(r.v?.controlConformity==='NA'||!r.v?'P':r.v.controlConformity)}${statusCell(r.cdlResult)}</tr>`).join('')}<tr><th colspan="4">Classificação consolidada</th><td colspan="2">${esc(p.cdl.value||p.cdl.reason)}</td>${statusCell(p.cdlStatus)}</tr></table>${photoMajorityNote(p.cdlDecision)}<p>Limites: 80° a 90° ≤ 10%; acima de 90°: Limitada ≤ 2,5%, Totalmente limitada = 0%. Comparação por igualdade da categoria declarada. ${p.rows.length!==3?'Consolidação informativa para quantidade diferente de três.':''}</p>`}
function photoCdlDetail(r){const v=r.v;if(!v)return `<h2>15. Controle da distribuição luminosa — Amostra ${esc(r.s.id)}</h2><p>IES não associado. Importe o arquivo desta amostra.</p>`;return `<h2>15. Controle da distribuição luminosa — Amostra ${esc(r.s.id)}</h2>${cdlValidationReport(v)}<p>Categoria declarada: ${esc(state.declared.cdlClass||'Não declarada')}. Comparação: <b class="${statusClass(r.cdlResult)}">${r.cdlResult}</b>.</p>`}
function photoCurvePage(s){return `<h2>16. Curva de distribuição luminosa — Amostra ${esc(s.id)}</h2><p>${nl(s.iesCurveText||'Nenhuma informação de IES associada a esta amostra.')}</p>${validCurveImage(s.iesCurveData)?`<figure class="fig official-curve"><img src="${esc(s.iesCurveData)}" alt="Curva da amostra ${esc(s.id)}"><figcaption class="figcap">${esc(s.iesCurveCaption||'Curva de distribuição luminosa')}</figcaption></figure>`:'<p>Imagem da curva de distribuição luminosa não fornecida.</p>'}`}

const IP_MODES=['','IP66 – conjunto','IP66 – compartimentos separados','IP66 óptico / IP44 controlador','Não contratado'];
function ipApplicable(s){return IP_MODES.slice(1,4).includes(s.ipMode)}
function ipRequirements(s){if(!ipApplicable(s))return [];const req=[['Proteção contra poeira IP6X (conjunto ou óptico)',s.ipDust],['Proteção contra água IPX6 (conjunto ou óptico)',s.ipWater]];if(s.ipMode===IP_MODES[2])req.push(['Compartimento do controlador – IP6X',s.ipDriverSolid],['Compartimento do controlador – IPX6',s.ipDriverWater]);if(s.ipMode===IP_MODES[3])req.push(['Grau IP65 ou superior do próprio controlador comprovado',s.ipDriverProof],['Alojamento do controlador – IP4X',s.ipDriverSolid],['Alojamento do controlador – IPX4',s.ipDriverWater]);return req}
function ipStatus(s){if(!ipApplicable(s))return s.ipMode==='Não contratado'?'NCS':'NE';const vals=ipRequirements(s).map(x=>x[1]);return vals.includes('NC')?'NC':vals.every(v=>v==='C')?'C':'P'}
function ipSummary(){const a=state.samples.filter(ipApplicable).map(ipStatus);return a.includes('NC')?'NC':a.includes('P')?'P':a.length?'C':state.samples.every(s=>s.ipMode==='Não contratado')?'NCS':'NE'}
function ipForm(){return `<div class="notice"><b>Portaria 62/2022, Anexo I, 4.1.5.1 e 4.1.5.2.</b> IP66 para as partes vitais. Se o próprio controlador tiver IP65 ou superior comprovado, admite-se alojamento IP44. Referência: ABNT NBR IEC 60598-1:2010. Selecione somente as amostras ensaiadas; C/NC por verificação é uma decisão do responsável, não deduzida somente dos parâmetros de ensaio.</div>${state.samples.map((s,i)=>{const p='samples.'+i+'.';const opts=['','C','NC'];return `<div class="validator-box"><h4>Amostra ${esc(s.id)}</h4>${select(p+'ipMode','Configuração / escopo',IP_MODES)}<div class="mini-note">IP declarado da luminária: ${esc(state.sample.ip||'Não informado')}. C = atende; NC = não atende; vazio = pendente.</div><h4>IP66 – conjunto ou compartimento óptico</h4><div class="grid-2">${select(p+'ipDust','IP6X – poeira',opts)}${select(p+'ipWater','IPX6 – água',opts)}</div><h4>Parâmetros do ensaio (opcionais)</h4><div class="grid-2">${input(p+'ipDustHours','Exposição à poeira (h)','number')}${input(p+'ipWaterMinutes','Exposição à água (min)','number')}${input(p+'ipWaterFlow','Vazão de água (L/min)','number')}${input(p+'ipWaterDistance','Distância do bico (mm)','number')}${input(p+'ipWaterNozzle','Diâmetro do bico (mm)','number')}</div><details ${s.ipMode===IP_MODES[2]||s.ipMode===IP_MODES[3]?'open':''}><summary>Alojamento separado do controlador (se aplicável)</summary><div class="grid-2">${select(p+'ipDriverSolid','Proteção contra sólidos – IP6X ou IP4X',opts)}${select(p+'ipDriverWater','Proteção contra água – IPX6 ou IPX4',opts)}${select(p+'ipDriverProof','IP65 ou superior do controlador comprovado',opts)}${input(p+'ipDriverReference','Referência da comprovação (opcional)')}</div></details>${textarea(p+'ipNotes','Observações / evidências / condições de ensaio')}<div class="mini-note" id="ip-status-${i}">Resultado: ${ipStatus(s)}</div></div>`}).join('')}`}
function ipSummaryTable(c){return `<table class="report-table"><tr class="title-row"><th colspan="3">Ensaios de Tipo – Segurança</th></tr><tr><th>Portaria Inmetro nº 62/2022</th><th>Ensaio / Verificação</th><th>Resultado</th></tr><tr><td>4.1.5</td><td>Grau de proteção</td><td class="${statusClass(c.ip)}">${c.ip}</td></tr></table>`}
function ipPages(c){
 const samples=state.samples.filter(ipApplicable);if(!samples.length)return [];
 const title='Ensaio de segurança – Grau de proteção (Item 4.1.5 da Portaria Inmetro nº 62/2022)';
 const reference='<p>Referência: itens 4.1.5.1 e 4.1.5.2; ABNT NBR IEC 60598-1:2010. O resultado considera apenas as verificações selecionadas e efetivamente avaliadas.</p>';
 const wrap=x=>`<div class="ip-report-content">${x}</div>`;
 const heading=continued=>`<h2>${title}${continued?' (continuação)':''}</h2>${reference}`;
 const block=x=>`<div class="ip-report-block">${x}</div>`;
 const label=(s,continued=false)=>`<h3>Amostra ${esc(s.id)}${continued?' (continuação)':''}</h3>`;
 const probe=document.createElement('div');probe.className='report-page ip-page-probe';probe.setAttribute('aria-hidden','true');document.body.appendChild(probe);
 const pages=[];let content=heading(false),count=0;
 const fits=x=>{probe.innerHTML=wrap(x);return probe.firstElementChild.getBoundingClientRect().height<=235*96/25.4};
 const flush=()=>{if(count){pages.push(page(wrap(content)));content=heading(true);count=0}};
 const add=x=>{content+=x;count++};
 try{
 for(const s of samples){
   const core=`${label(s)}<p>${esc(s.ipMode)}. Grau declarado: ${esc(state.sample.ip||'Não informado')}.</p><table class="report-table"><tr><th>Ensaio / Verificação</th><th>Resultado</th></tr>${ipRequirements(s).map(([name,v])=>`<tr><td class="left">${esc(name)}</td><td class="${statusClass(v||'P')}">${esc(v||'P')}</td></tr>`).join('')}<tr><th>Resultado do item 4.1.5</th><td class="${statusClass(ipStatus(s))}"><b>${ipStatus(s)}</b></td></tr></table>${ipParameters(s)}`;
   const notes=[];if(s.ipMode===IP_MODES[3]&&s.ipDriverReference)notes.push(['Comprovação do IP do controlador',String(s.ipDriverReference)]);if(s.ipNotes)notes.push(['Observações',String(s.ipNotes)]);
   const note=(name,text)=>`<p><b>${esc(name)}:</b> ${nl(text)}</p>`;
   const full=block(core+notes.map(([name,text])=>note(name,text)).join(''));
   if(fits(content+full)){add(full);continue;}
   // A whole sample is kept together when it fits on a new sheet.
   if(count&&fits(heading(true)+full)){flush();add(full);continue;}
   // Long observations may continue on another sheet without losing the sample identity.
   if(count&&!fits(content+block(core)))flush();add(block(core));
   for(const [name,text] of notes){let remaining=text;let first=true;while(remaining.length){const noteName=first?name:name+' (continuação)';let prefix=count?'':label(s,true);let whole=block(prefix+note(noteName,remaining));if(fits(content+whole)){add(whole);break;}if(count){flush();prefix=label(s,true);whole=block(prefix+note(noteName,remaining));if(fits(content+whole)){add(whole);break;}}
   let lo=1,hi=remaining.length,best=0;while(lo<=hi){const m=Math.floor((lo+hi)/2);if(fits(content+block(prefix+note(noteName,remaining.slice(0,m))))){best=m;lo=m+1}else hi=m-1}if(!best)best=Math.min(remaining.length,100);const cut=remaining.slice(0,best).search(/\s+\S*$/);if(cut>best*0.8)best=cut+1;add(block(prefix+note(noteName,remaining.slice(0,best))));remaining=remaining.slice(best);first=false;flush();}}
 }
 flush();return pages;
 }finally{probe.remove()}
}
function ipParameters(s){const a=[['Período de exposição à poeira (h)',s.ipDustHours],['Período de exposição à água (min)',s.ipWaterMinutes],['Vazão (L/min)',s.ipWaterFlow],['Distância do bico (mm)',s.ipWaterDistance],['Diâmetro do bico (mm)',s.ipWaterNozzle]].filter(x=>String(x[1]??'').trim());return a.length?`<table class="report-table"><tr><th>Parâmetro – IP66</th><th>Valor medido</th></tr>${a.map(([k,v])=>`<tr><td class="left">${esc(k)}</td><td>${esc(v)}</td></tr>`).join('')}</table>`:''}

function calc(){ensureHarmonicSamples();const res={ip:ipSummary()};const powerMax=num(state.criteria.powerMaxPercent)||110;let hasPower=false,okPower=true;state.samples.forEach(s=>{const p=pct(s.powerMeasured,state.declared.power);if(p!==null){hasPower=true;if(p-powerMax>1e-9)okPower=false}});res.power=state.samples.some(s=>num(s.powerMeasured)!==null)&&(num(state.declared.power)===null||num(state.declared.power)<=0)?'P':statusFromBool(okPower,hasPower&&num(state.declared.power)!==null);
let hasPf=false,okPf=true;const pfMin=num(state.criteria.pfMin)||0.92;state.samples.forEach(s=>{const v=num(s.pfMeasured);if(v!==null){hasPf=true;if(v<pfMin)okPf=false}});res.pf=statusFromBool(okPf,hasPf);
const dev=num(state.criteria.variationPercent)||10;const vStatus=allWithinPct('voltageOutMeasured',state.declared.voltageOut,dev);const cStatus=allWithinPct('currentOutMeasured',state.declared.currentOut,dev);res.output=(vStatus==='NC'||cStatus==='NC')?'NC':(vStatus==='C'&&cStatus==='C')?'C':'P';res.inputCurrent=allWithinPct('inputCurrentMeasured',state.declared.inputCurrent,dev);
let hasH=false,okH=true;state.harmonics.forEach(r=>{const lim=num(r.limit);sampleIds().forEach(id=>{const v=num(r.values[id]);if(v!==null&&lim!==null){hasH=true;if(v>lim)okH=false}})});res.harmonics=statusFromBool(okH,hasH);
const effs=state.samples.map(s=>{const flux=num(s.flux),p=num(s.photoPowerMeasured);return flux!==null&&flux>=0&&p!==null&&p>0?flux/p:null});const effValid=effs.filter(v=>v!==null);const avgEff=effValid.length?effValid.reduce((a,b)=>a+b,0)/effValid.length:null;const eeMin=eeMinMeasured[state.declared.eeClass];res.efficiency=avgEff!==null&&eeMin===undefined?'P':statusFromBool(avgEff!==null&&avgEff>=eeMin,avgEff!==null&&eeMin!==undefined);
const range=tccRange(state.declared.cct);let hasT=false,okT=true;state.samples.forEach(s=>{const v=num(s.cctMeasured);if(v!==null){hasT=true;if(!range||v<range.min||v>range.max)okT=false}});res.tcc=hasT&&!range?'P':statusFromBool(okT,hasT&&range);
let hasCri=false,okCri=true;const criMin=num(state.declared.criMin)||70;state.samples.forEach(s=>{const v=num(s.criMeasured);if(v!==null){hasCri=true;if(v<criMin)okCri=false}});res.cri=statusFromBool(okCri,hasCri);
res.tm21=thermalSummary('led');res.driver=thermalSummary('driver');const phot=photoSummary();res.distribution=phot.distStatus;res.lightControl=phot.cdlStatus;res.effs=effs;res.avgEff=avgEff;res.eeMeasured=classifyEE(avgEff);res.tccRange=range;return res}
function pill(s){return `<span class="result-pill pill-${s}">${s}</span>`}
function statusClass(s){return s==='C'?'ok':s==='NC'?'bad':'na'}
function validLogo(v){return typeof v==='string'&&v.length<=1800000&&/^data:image\/(?:png|jpeg|webp);base64,[A-Za-z0-9+/]+={0,2}$/.test(v)}
function logoMarkup(){return validLogo(state.branding?.logoDataUrl)?`<img src="${esc(state.branding.logoDataUrl)}" alt="Advanced Labs">`:'ADVANCED LABS'}
function brandingForm(){return `<div class="notice">Carregue a logo da Advanced Labs para o cabeçalho de todas as páginas. A marca d’água e os dados do laboratório permanecem no padrão atual. A logo é salva no JSON completo e no JSON desta aba.</div><h4>Prévia da logo</h4><div class="branding-preview">${logoMarkup()}</div><div class="field"><label>Selecionar logo (PNG, JPEG ou WebP)</label><input type="file" accept="image/png,image/jpeg,image/webp" onchange="loadBrandLogo(event)"></div><div class="btn-row"><button class="small ghost" onclick="clearTab('personalizacao')">Restaurar logo padrão</button></div><div class="mini-note">A imagem é redimensionada proporcionalmente para caber no cabeçalho. PNG com fundo transparente é recomendado. Limpar todas as abas do relatório preserva a logo.</div>`}
function loadBrandLogo(ev){const f=ev.target.files[0];if(!f)return;ev.target.value='';if(!['image/png','image/jpeg','image/webp'].includes(f.type)||f.size>10000000){alert('Selecione PNG, JPEG ou WebP de até 10 MB.');return}const url=URL.createObjectURL(f),im=new Image();im.onerror=()=>{URL.revokeObjectURL(url);alert('Não foi possível abrir a imagem.')};im.onload=()=>{try{const scale=Math.min(1,900/im.naturalWidth,350/im.naturalHeight);const canvas=document.createElement('canvas');canvas.width=Math.max(1,Math.round(im.naturalWidth*scale));canvas.height=Math.max(1,Math.round(im.naturalHeight*scale));canvas.getContext('2d').drawImage(im,0,0,canvas.width,canvas.height);const data=canvas.toDataURL('image/png');if(!validLogo(data))throw new Error('Imagem muito grande.');commitTabChange(()=>{state.branding.logoDataUrl=data})}catch(e){alert('Não foi possível carregar a logo: '+e.message)}finally{URL.revokeObjectURL(url)}};im.src=url}
function page(content){return `<section class="report-page"><div class="watermark">ADVANCED LABS</div><div class="report-header"><div class="report-title">Relatório de ensaio N° ${esc(state.meta.reportNo)}</div><div class="lab-logo${validLogo(state.branding?.logoDataUrl)?' custom-logo':''}">${logoMarkup()}<span>${esc(state.lab.cnpj)}</span></div></div><div class="report-content">${content}</div><div class="report-footer"><div class="revision">${esc(state.meta.revision)}</div><div class="footer-note">Os resultados apresentados no presente documento têm significação restrita e se aplicam somente ao objeto ensaiado ou calibrado. A sua reprodução só poderá ser feita integralmente, reproduções parciais só poderão ser feitas mediante a prévia autorização do laboratório emitente.</div><div class="footer-lab">${esc(state.lab.name)}</div><div class="footer-address">${esc(state.lab.address)}<br>Tel.: ${esc(state.lab.phone)} E-mail: ${esc(state.lab.email)}</div></div></section>`}
function summaryTable(c){return `<table class="report-table"><tr class="title-row"><th colspan="3">Ensaios de Tipo - Eficiência Energética</th></tr><tr><th>Portaria do<br>Inmetro N°<br>62/2022</th><th>Ensaio / Verificação</th><th>Resultados</th></tr>${summaryRows.map(r=>`<tr><td>${r[0]}</td><td>${esc(r[1])}</td><td class="${statusClass(c[r[2]])}">${c[r[2]]}</td></tr>`).join('')}</table><table class="report-table"><tr><th colspan="2">Legenda</th></tr><tr><td>C</td><td class="left">Conforme - A amostra ensaiada atende as especificações normativas</td></tr><tr><td>NC</td><td class="left">Não conforme - A amostra ensaiada não atende as especificações normativas</td></tr><tr><td>NA</td><td class="left">Não aplicável</td></tr><tr><td>P</td><td class="left">Pendente: dados insuficientes para concluir a avaliação</td></tr><tr><td>NE</td><td class="left">Não ensaiado / não selecionado</td></tr><tr><td>NCS</td><td class="left">Não contratado pelo solicitante</td></tr></table>`}
function powerReviewNote(){const min=num(state.criteria.powerReviewMinPercent);if(min===null||min<=0||min>100)return '';const low=state.samples.map(s=>({id:s.id,p:pct(s.powerMeasured,state.declared.power)})).filter(s=>s.p!==null&&min-s.p>1e-9);if(!low.length)return '';return `<p style="font-size:10px;line-height:1.3;margin:6px 0"><b>Alerta de conferência (critério interno, não normativo):</b> ${low.map(s=>`Amostra ${esc(s.id)}: ${fmt(s.p)}%`).join('; ')} da potência declarada, abaixo do limite de alerta de ${fmtFlex(min)}%. Verificar a declaração, a identificação da amostra e os dados de medição. Este alerta não altera o resultado do item 4.2.1.</p>`}
function powerTable(c){return `<h2>4. Potência total do circuito (Item 4.2.1 da Portaria do Inmetro N° 62/2022)</h2><table class="report-table"><tr><th colspan="5">Tensão de ensaio: ${esc(state.meta.testVoltage)}</th></tr><tr><th>Amostra</th><th>Potência medida (W)</th><th>Potência declarada (W)</th><th>Percentual da potência declarada (%)</th><th>Limite superior (% da declarada)</th></tr>${state.samples.map((s,i)=>`<tr><td>${esc(s.id)}</td><td>${fmt(num(s.powerMeasured),2)}</td>${i===0?`<td rowspan="${state.samples.length}">${esc(state.declared.power)}</td>`:''}<td>${fmt(pct(s.powerMeasured,state.declared.power),2)}</td>${i===0?`<td rowspan="${state.samples.length}">${fmtFlex(num(state.criteria.powerMaxPercent)||110)}</td>`:''}</tr>`).join('')}</table>${powerReviewNote()}`}
function pfTable(c){return `<h2>5. Fator de potência (Item 4.2.2 da Portaria do Inmetro N° 62/2022)</h2><table class="report-table"><tr><th colspan="4">Tensão de ensaio: ${esc(state.meta.testVoltage)}</th></tr><tr><th>Amostra</th><th>Fator de potência declarado</th><th>Fator de potência mínimo aceitável</th><th>Fator de potência encontrado</th></tr>${state.samples.map(s=>`<tr><td>${esc(s.id)}</td><td>${esc(state.declared.pf)}</td><td>${esc(state.criteria.pfMin)}</td><td>${esc(s.pfMeasured)}</td></tr>`).join('')}</table>`}
function outTables(){const dev=`±${esc(state.criteria.variationPercent)}`;return `<h2>6. Tensão e corrente de saída (Item 4.2.3 da Portaria do Inmetro N° 62/2022)</h2><table class="report-table"><tr><th colspan="5">Tensão de alimentação de ensaio: ${esc(state.meta.testVoltage)}</th></tr><tr><th>Amostra</th><th>Tensão de saída declarada (Vcc)</th><th>Tensão de saída medida (Vcc)</th><th>Percentual da tensão declarada (%)</th><th>Variação máxima permitida (%)</th></tr>${state.samples.map((s,i)=>`<tr><td>${esc(s.id)}</td>${i===0?`<td rowspan="${state.samples.length}">${esc(state.declared.voltageOut)||'Não informado'}</td>`:''}<td>${esc(s.voltageOutMeasured)}</td><td>${fmt(pct(s.voltageOutMeasured,state.declared.voltageOut),2)}</td>${i===0?`<td rowspan="${state.samples.length}">${dev}</td>`:''}</tr>`).join('')}</table><table class="report-table"><tr><th colspan="5">Tensão de alimentação de ensaio: ${esc(state.meta.testVoltage)}</th></tr><tr><th>Amostra</th><th>Corrente de saída declarada (Acc)</th><th>Corrente de saída medida (Acc)</th><th>Percentual da corrente declarada (%)</th><th>Variação máxima permitida (%)</th></tr>${state.samples.map((s,i)=>`<tr><td>${esc(s.id)}</td>${i===0?`<td rowspan="${state.samples.length}">${esc(state.declared.currentOut)||'Não informado'}</td>`:''}<td>${esc(s.currentOutMeasured)}</td><td>${fmt(pct(s.currentOutMeasured,state.declared.currentOut),2)}</td>${i===0?`<td rowspan="${state.samples.length}">${dev}</td>`:''}</tr>`).join('')}</table>${[state.declared.voltageOut,state.declared.currentOut].some(v=>num(v)===null||num(v)<=0)?'<p class="mini-note">Valores declarados insuficientes para concluir a comparação de tensão e corrente de saída.</p>':''}`}
function inputCurrentTable(){return `<h2>7. Corrente de Alimentação (Item 4.2.4 da Portaria do Inmetro N° 62/2022)</h2><table class="report-table"><tr><th colspan="5">Tensão de alimentação de ensaio: ${esc(state.meta.testVoltage)}</th></tr><tr><th>Amostra</th><th>Corrente de alimentação declarada (A)</th><th>Corrente de alimentação medida (A)</th><th>Percentual da corrente declarada (%)</th><th>Variação máxima permitida (%)</th></tr>${state.samples.map((s,i)=>`<tr><td>${esc(s.id)}</td>${i===0?`<td rowspan="${state.samples.length}">${esc(state.declared.inputCurrent)||'Não informado'}</td>`:''}<td>${esc(s.inputCurrentMeasured)}</td><td>${fmt(pct(s.inputCurrentMeasured,state.declared.inputCurrent),2)}</td>${i===0?`<td rowspan="${state.samples.length}">±${esc(state.criteria.variationPercent)}</td>`:''}</tr>`).join('')}</table>${num(state.declared.inputCurrent)===null||num(state.declared.inputCurrent)<=0?'<p class="mini-note">Valor declarado não disponível; comparação pendente.</p>':''}`}
function harmonicsTable(){return `<h2>8. Limite de harmônicas (Item 4.2.4 da Portaria do Inmetro N° 62/2022)</h2><table class="report-table"><tr><th colspan="${2+state.samples.length}">Limite de Harmônicas (IEC 61000-3-2)</th></tr><tr><th colspan="${2+state.samples.length}">Tensão de alimentação de ensaio: ${esc(state.meta.testVoltage)}</th></tr><tr><th rowspan="2">Ordem</th><th rowspan="2">Correntes harmônicas máximas permitidas expressas como percentagem da corrente de entrada na frequência fundamental (%)</th><th colspan="${state.samples.length}">Amostra</th></tr><tr>${state.samples.map(s=>`<th>${esc(s.id)}</th>`).join('')}</tr>${state.harmonics.map(r=>`<tr><td>${r.order}</td><td>${esc(r.limit)}</td>${state.samples.map(s=>{const v=num(r.values[s.id]);const lim=num(r.limit);return `<td class="${v!==null&&lim!==null&&v>lim?'bad':''}">${esc(r.values[s.id]||'')}</td>`}).join('')}</tr>`).join('')}</table>`}
function efficiencyTable(c){return `<h2>9. Eficiência energética (Item 4.2.5 da Portaria do Inmetro N° 62/2022)</h2><table class="report-table"><tr><th>Classe de Eficiência Energética</th><th>Nível de Eficiência Energética (lm/W)</th><th>Valor mínimo aceitável medido (lm/W)</th></tr>${Object.keys(eeMinMeasured).map(k=>`<tr><td>${k}</td><td>${eeNominalClass[k]}</td><td>${eeMinMeasured[k]}</td></tr>`).join('')}</table><table class="report-table"><tr><th colspan="4">Tensão de alimentação de ensaio: ${esc(state.meta.testVoltage)}</th></tr><tr><th>Amostra</th><th>Fluxo Luminoso (lm)</th><th>Potência fotométrica (W)</th><th>Eficiência Energética (lm/W)</th></tr>${state.samples.map((s,i)=>`<tr><td>${esc(s.id)}</td><td>${fmt(num(s.flux),1)}</td><td>${esc(s.photoPowerMeasured)}</td><td>${fmt(c.effs[i],2)}</td></tr>`).join('')}<tr><th colspan="2">Média de E.E. Medida (lm/W)</th><th>Classe E.E classificada</th><th>Resultado</th></tr><tr><td colspan="2">${fmt(c.avgEff,2)}</td><td>${esc(c.eeMeasured)}</td><td class="${statusClass(c.efficiency)}">${c.efficiency}</td></tr></table>`}
function tccTable(c){const range=c.tccRange;return `<h2>10. Temperatura de cor correlata (Item 4.2.6 da Portaria do Inmetro N° 62/2022)</h2><h3 class="center">Tabela 2 – Referência para Temperatura de cor correlata</h3><table class="report-table"><tr><th colspan="3">Temperatura de cor (K)</th></tr><tr><th>Valor Mínimo</th><th>Valor Declarado</th><th>Valor Máximo</th></tr>${Object.keys(nominalCct).map(k=>`<tr><td>${nominalCct[k][0].toLocaleString('pt-BR')}</td><td>${Number(k).toLocaleString('pt-BR')}</td><td>${nominalCct[k][1].toLocaleString('pt-BR')}</td></tr>`).join('')}<tr><td>TCC Flexível (2800 – 5600K)</td><td>TF ± ΔT</td><td></td></tr><tr><td colspan="3" class="small-text left">1) TF deve ser escolhido em passos de 100 K, excluindo os valores nominais listados acima. 2) ΔT = 1,1900 x 10⁻⁸ x T³ - 1,5434 x 10⁻⁴ x T² + 0,7168 x T - 902,55.</td></tr></table><table class="report-table"><tr><th colspan="5">Tensão de alimentação de ensaio: ${esc(state.meta.testVoltage)}</th></tr><tr><th>Amostra</th><th>Valor declarado (K)</th><th>Mínimo permitido (K)</th><th>Máximo permitido (K)</th><th>Valor encontrado (K)</th></tr>${state.samples.map((s,i)=>`<tr><td>${esc(s.id)}</td>${i===0?`<td rowspan="${state.samples.length}">${esc(state.declared.cct)}</td><td rowspan="${state.samples.length}">${range?fmtFlex(range.min,0):''}</td><td rowspan="${state.samples.length}">${range?fmtFlex(range.max,0):''}</td>`:''}<td>${esc(s.cctMeasured)}</td></tr>`).join('')}</table>`}
function criTable(){return `<h2>11. Índice de reprodução de cor (Item 4.2.7 da Portaria do Inmetro N° 62/2022)</h2><table class="report-table"><tr><th colspan="3">Tensão de alimentação de ensaio: ${esc(state.meta.testVoltage)}</th></tr><tr><th>Amostra</th><th>Valor Especificado (Ra)</th><th>Valor encontrado (Ra)</th></tr>${state.samples.map((s,i)=>`<tr><td>${esc(s.id)}</td>${i===0?`<td rowspan="${state.samples.length}">≥${esc(state.declared.criMin)}</td>`:''}<td>${esc(s.criMeasured)}</td></tr>`).join('')}</table>`}
function cdlFigure(){return state.cdlImage&&state.cdlImage.dataUrl?`<figure class="fig"><img src="${state.cdlImage.dataUrl}" alt="${esc(state.cdlImage.caption)}"><figcaption class="figcap">${esc(state.cdlImage.caption||'Curva de distribuição luminosa')}</figcaption></figure>`:'<div class="empty-msg">Nenhuma imagem de curva CDL adicionada.</div>'}
const thermalTableLimits={36000:77.35,38500:75.98,42000:74.11,44000:73.06,48000:71.01,49500:70.25,50000:70};
function thermalNumber(v){const t=String(v??'').trim();if(!/^-?\d+(?:[,.]\d+)?$/.test(t))return null;const n=Number(t.replace(',','.'));return Number.isFinite(n)?n:null}
function thermalHas(v){return String(v??'').trim()!==''}
function thermalChecks(s,kind){
 const n=k=>thermalNumber(s[k]),has=k=>thermalHas(s[k]);
 const pair=(a,b,fn,positive=false)=>{const x=n(a),y=n(b);return x===null||y===null||(positive&&(x<=0||y<=0))?'P':fn(x,y)?'C':'NC'};
 const t=n('thermalTmHours'),dur=n('thermalLmHours'),maint=n('thermalTmPercent'),lim=thermalTableLimits[t];
 const ready=keys=>keys.every(has);
 if(kind==='led')return [
 ['Temperatura máxima no TMP (ISTMT < LM-80)',pair('thermalLedTemp','thermalLmTemp',(x,y)=>x<y)],
 ['Corrente por LED (ISTMT ≤ LM-80)',pair('thermalLedCurrent','thermalLmCurrent',(x,y)=>x<=y,true)],
 ['Prazo de projeção e manutenção TM-21',t===null||dur===null||dur<=0||lim===undefined||maint===null||maint<0||maint>100||t>6*dur?'P':maint>=lim?'C':'NC'],
 ['Documentação, ponto TMP e condições do ensaio',s.thermalLedConfirmed==='Sim'&&ready(['thermalLedModel','thermalTmp','thermalLmRef','thermalTmRef','thermalLedEvidence'])?'C':'P']];
 return [ ['Temperatura tc (medida ≤ limite para 50.000 h)',pair('thermalDriverTc','thermalDriverLimit',(x,y)=>x<=y)],
 ['Condições nominais, ambiente de 35 °C e evidência técnica',s.thermalDriverConfirmed==='Sim'&&n('thermalAmbient')!==null&&ready(['thermalVoltage','thermalDriverModel','thermalDriverRef','thermalDriverPoint'])?'C':'P'] ];
}
function thermalScope(s,kind){const led=kind==='led',scope=s[led?'thermalLedScope':'thermalDriverScope'];if(scope==='Sim'||scope==='Não')return scope;return thermalHas(s[led?'thermalLedTemp':'thermalDriverTc'])?'Sim':''}
function thermalResult(s,kind){const scope=thermalScope(s,kind);if(scope!=='Sim')return scope==='Não'?'NA':'P';const checks=thermalChecks(s,kind);if(checks.some(x=>x[1]==='NC'))return 'NC';return checks.some(x=>x[1]==='P')?'P':'C'}

function thermalSummary(kind){const selected=state.samples.filter(s=>thermalScope(s,kind)==='Sim');if(!selected.length)return state.samples.every(s=>thermalScope(s,kind)==='Não')?'NA':'P';const r=selected.map(s=>thermalResult(s,kind));return r.includes('NC')?'NC':r.includes('P')?'P':'C'}

function thermalForm(){return `<div class="notice"><b>Registro de temperaturas:</b> preencha somente os dados disponíveis. A temperatura medida seleciona automaticamente a amostra para o ensaio, salvo se marcada como Não. A marca do LED e a documentação são opcionais para registrar as medições. Sem evidência suficiente, a conclusão normativa fica pendente.</div>${state.samples.map((s,i)=>{const f=(k,l)=>input('samples.'+i+'.'+k,l),sel=(k,l,opts)=>select('samples.'+i+'.'+k,l,opts),note=(k,l)=>textarea('samples.'+i+'.'+k,l);return `<div class="validator-box"><h4>Amostra ${esc(s.id)}${s.serialNumber?' – Série '+esc(s.serialNumber):''}</h4><div class="grid-2">${f('thermalAmbient','Temperatura ambiente (°C)')}${f('thermalVoltage','Tensão de ensaio (V)')}</div><h4>LED – Manutenção do fluxo luminoso</h4><div class="grid-2">${f('thermalLedTemp','Temperatura máxima medida (°C)')}${f('thermalLmTemp','Temperatura de referência LM-80 (°C), se disponível')}${f('thermalLedCurrent','Corrente por LED (mA), se conhecida')}${sel('thermalLifeMetric','Manutenção de fluxo (opcional)',['','L70','L80'])}${f('thermalLifeHours','Vida projetada / reportada (h), se disponível')}</div>${note('thermalLedNote','Observações LED (opcional)')}<h4>Driver – Qualificação do dispositivo de controle</h4><div class="grid-2">${f('thermalDriverTc','Temperatura tc medida (°C)')}${f('thermalDriverLimit','Limite tc para 50.000 h (°C), se disponível')}</div>${note('thermalDriverNote','Observações driver (opcional)')}<details style="margin-top:12px;border-top:1px solid #ddd;padding-top:8px"><summary style="cursor:pointer;font-weight:bold;color:#4b2367">Informações adicionais e documentação (opcional)</summary><div class="grid-2" style="margin-top:8px">${sel('thermalLedScope','Avaliar LED? (vazio = automático)',['','Sim','Não'])}${sel('thermalDriverScope','Avaliar driver? (vazio = automático)',['','Sim','Não'])}${f('thermalStart','Início do ensaio (data/hora)')}${f('thermalEnd','Fim do ensaio (data/hora)')}</div><h4>Documentação LED</h4><div class="grid-2">${f('thermalLedBrand','Marca do LED (se conhecida)')}${f('thermalLedModel','Modelo / identificação LED (se conhecido)')}</div><div class="grid-2">${sel('thermalTmp','Ponto TMP conforme fabricante',['','Ts','Tc','Tb'])}${f('thermalLmCurrent','Corrente LM-80 (mA)')}${f('thermalLmHours','Duração LM-80 (h)')}${f('thermalLmRef','Referência relatório LM-80')}${f('thermalTmRef','Referência cálculo TM-21')}${sel('thermalTmHours','Ponto final projetado (h)',['',...Object.keys(thermalTableLimits)])}${f('thermalTmPercent','Manutenção projetada (%)')}</div>${f('thermalLedEvidence','Referência da foto do termopar e diagrama TMP')}${sel('thermalLedConfirmed','Documentos, TMP, fixação, equilíbrio e condições verificados?',['','Sim','Não'])}<h4>Documentação driver</h4>${f('thermalDriverModel','Fabricante e modelo driver (se conhecido)')}${f('thermalDriverRef','Datasheet / documento de vida útil')}${f('thermalDriverPoint','Localização tc (marcação ou figura)')}${sel('thermalDriverConfirmed','Condições nominais, ambiente 35 °C, ponto tc e vida útil verificados?',['','Sim','Não'])}</details></div>`}).join('')}<h4>Observações gerais (opcionais)</h4>${textarea('manual.tm21Text','Manutenção do fluxo luminoso')}${textarea('manual.driverText','Qualificação do driver')}`}

function thermalPages(c){
 const pages=[];
 const resultCell=r=>`<td class="${statusClass(r)}">${esc(r)}</td>`;
 const paramTable=rows=>`<table class="report-table"><tr><th>Parâmetros</th><th>Especificado</th><th>Medido / informado</th></tr>${rows.map(([label,ref,val])=>`<tr><td class="left">${esc(label)}</td><td>${esc(ref||'—')}</td><td>${esc(val||'—')}</td></tr>`).join('')}</table>`;
 const checklist=rows=>`<table class="report-table"><tr><th>Ensaio / Verificação</th><th>Resultado</th></tr>${rows.map(([label,r])=>`<tr><td class="left">${esc(label)}</td>${resultCell(r)}</tr>`).join('')}</table>`;
 for(const kind of ['led','driver']){
  const led=kind==='led', result=led?c.tm21:c.driver, notes=led?state.manual.tm21Text:state.manual.driverText;
  const title=led?'12. Manutenção do fluxo luminoso da luminária – desempenho do componente LED (Item 4.2.8 da Portaria do Inmetro N° 62/2022)':'13. Qualificação do dispositivo de controle eletrônico CC ou CA para módulos de LED (Item 4.2.9 da Portaria do Inmetro N° 62/2022)';
  const chosen=state.samples.filter(s=>thermalScope(s,kind)==='Sim');
  if(!chosen.length){pages.push(page(`<h2>${title}</h2><p>Nenhuma amostra selecionada para este ensaio.</p>${checklist([['Resultado do item',result]])}${notes?`<p>${nl(notes)}</p>`:''}`));continue;}
  for(const [index,s] of chosen.entries()){
   const v=k=>thermalHas(s[k])?String(s[k]):'';
   const rr=thermalResult(s,kind);
   const checks=thermalChecks(s,kind);
   const labels=led?['Temperatura no ponto TMP em relação à referência LM-80.','Corrente de operação por LED em relação à corrente do LM-80.','Projeção TM-21 e manutenção de fluxo luminoso.','Documentação do componente, identificação do ponto TMP e condições do ensaio.']:['Temperatura tc medida em relação ao limite que assegura vida útil de 50.000 h.','Condições nominais de operação, ambiente de 35 °C, localização do ponto tc e documentação técnica.'];
   const rows=[['Temperatura ambiente (°C)','35',v('thermalAmbient')]];
   if(v('thermalVoltage'))rows.push(['Tensão de ensaio (V)','',v('thermalVoltage')]);
   if(led){
    rows.push([v('thermalTmp')?'Temperatura '+v('thermalTmp')+' do LED (°C)':'Temperatura medida no LED (°C)',v('thermalLmTemp'),v('thermalLedTemp')]);
    if(v('thermalLedCurrent')||v('thermalLmCurrent'))rows.push(['Corrente por LED (mA)',v('thermalLmCurrent'),v('thermalLedCurrent')]);
    if(v('thermalLifeMetric')||v('thermalLifeHours'))rows.push([(v('thermalLifeMetric')||'Vida útil')+' – valor projetado / reportado (h)','',v('thermalLifeHours')]);
    for(const [label,k] of [['Marca do LED','thermalLedBrand'],['Modelo / identificação do LED','thermalLedModel'],['Relatório LM-80','thermalLmRef'],['Referência TM-21','thermalTmRef']])if(v(k))rows.push([label,'',v(k)]);
   }else{
    rows.push(['Tc do driver (°C)',v('thermalDriverLimit'),v('thermalDriverTc')]);
    for(const [label,k] of [['Fabricante / modelo do driver','thermalDriverModel'],['Documento técnico','thermalDriverRef'],['Localização tc','thermalDriverPoint']])if(v(k))rows.push([label,'',v(k)]);
   }
   const note=v(led?'thermalLedNote':'thermalDriverNote');
   let body=`<h2>${title}${index?' (continuação)':''}</h2><p><b>Amostra ${esc(s.id)}</b>${s.serialNumber?' – Série '+esc(s.serialNumber):''}</p>`;
   body+=checklist([...checks.map((x,i)=>[labels[i],x[1]]),['Resultado da amostra',rr]]);
   body+=paramTable(rows);
   if(rr==='P')body+='<p>As temperaturas medidas são apresentadas mesmo quando não há dados de referência ou documentação suficiente para concluir a conformidade.</p>';
   if(note)body+=`<p><b>Observações:</b> ${nl(note)}</p>`;
   if(index===chosen.length-1){if(notes)body+=`<p><b>Observações gerais:</b> ${nl(notes)}</p>`;body+=checklist([['Resultado do item (amostras ensaiadas)',result]]);}
   pages.push(page(body));
  }
 }
 return pages;
}

function curveSection(){return `<h2>16. Curva de distribuição luminosa</h2><p>${nl(state.manual.curveText||'Informações da curva de distribuição luminosa podem ser inseridas neste campo.')}</p>${cdlFigure()}`}
function figuresBlock(){if(!state.images.length)return'<div class="empty-msg">Nenhuma imagem adicionada.</div>';return state.images.map((img,i)=>img.dataUrl?`<figure class="fig"><img src="${img.dataUrl}" alt="${esc(img.caption)}"><figcaption class="figcap">${esc(img.caption||('Figura '+(i+1)))}</figcaption></figure>`:`<figure class="fig placeholder"><div>Imagem não carregada</div><figcaption class="figcap">${esc(img.caption||('Figura '+(i+1)))}</figcaption></figure>`).join('')}
function introPage(){return page(`<h1>${esc(state.meta.title)}</h1><h2>1. Cliente</h2><p><b>${esc(state.client.name)}</b></p><p>${nl(state.client.address)}</p><p>Contato: ${esc(state.client.contact)} ${state.client.email?`<span class="muted">${esc(state.client.email)}</span>`:''}</p><h2>2. Amostra</h2><p>Número do orçamento: ${esc(state.sample.quoteNumber)}</p><p>Pedido de Ensaio: ${esc(state.sample.order)}</p><p>Data de recebimento da amostra: ${esc(state.sample.receivedDate)}</p><p>Fabricante: ${esc(state.sample.manufacturer)}</p><p>Modelo: ${esc(state.sample.model)}</p><p>Quantidade de amostras: ${esc(state.sample.quantity)}</p><table class="report-table"><tr><th>Amostra</th><th>Número de série</th><th>Data de fabricação</th></tr>${state.samples.map(s=>`<tr><td>${esc(s.id)}</td><td>${esc(s.serialNumber)||'—'}</td><td>${esc(s.manufacturingDate)||'—'}</td></tr>`).join('')}</table><p>Lote: ${esc(state.sample.batch)}</p><p>Observação: ${esc(state.sample.observation)}</p><h3>Características gerais da amostra</h3><p class="indent">Tensão nominal: ${esc(state.sample.voltageNominal)}</p><p class="indent">Corrente nominal: ${esc(state.sample.currentNominal)}</p><p class="indent">Potência nominal: ${esc(state.sample.powerNominal)}</p><p class="indent">Frequência nominal: ${esc(state.sample.frequencyNominal)}</p><p class="indent">Grau de proteção: ${esc(state.sample.ip)}</p><h2>2.1. Imagens da amostra</h2>`) }
function missingDeclarationNote(){const fields=[['declared.power','Potência declarada'],['declared.pf','Fator de potência declarado'],['declared.voltageOut','Tensão de saída declarada'],['declared.currentOut','Corrente de saída declarada'],['declared.inputCurrent','Corrente de alimentação declarada'],['declared.cct','TCC declarada'],['declared.criMin','IRC mínimo declarado'],['declared.eeClass','Classe de eficiência energética'],['declared.distType','Tipo fotométrico declarado'],['declared.distLong','Distribuição longitudinal declarada'],['declared.cdlClass','CDL declarado'],['sample.voltageNominal','Tensão nominal'],['sample.currentNominal','Corrente nominal'],['sample.powerNominal','Potência nominal'],['sample.frequencyNominal','Frequência nominal'],['sample.ip','Grau de proteção']];const missing=fields.filter(([path])=>!String(getPath(path)??'').trim()).map(([,label])=>label);return missing.length?`<h3>Dados declarados não disponíveis</h3><p>${nl(state.criteria.missingDataObservation||defaultState().criteria.missingDataObservation)}</p><p><b>Campos:</b> ${esc(missing.join('; '))}.</p>`:''}
function finalPage(c){const statuses=summaryRows.map(r=>c[r[2]]);if(c.ip!=='NE'&&c.ip!=='NCS')statuses.push(c.ip);const hasNC=statuses.includes('NC');const allNA=statuses.every(s=>s==='NA');const pending=statuses.includes('P');return page(`<h2>Informações complementares</h2><p>${nl(state.criteria.measurementUncertainty)}</p>${missingDeclarationNote()}<h2>Conclusão</h2><p>${nl(state.manual.conclusion)}</p><div class="status-panel"><div class="status-card"><strong>Resultado geral</strong><span class="${hasNC?'bad':allNA||pending?'na':'ok'}">${hasNC?'Há itens não conformes':pending?'Há avaliações pendentes':allNA?'Sem dados avaliados':'Itens avaliados conformes'}</span></div><div class="status-card"><strong>Eficiência média</strong>${fmt(c.avgEff,2)} lm/W</div><div class="status-card"><strong>Classe medida</strong>${esc(c.eeMeasured||'')}</div></div><div class="sig-grid"><div class="sig">${esc(state.signature.responsible)}<br>${esc(state.signature.role)}<br>${esc(state.signature.crea)}</div><div class="sig">Data e assinatura</div></div>`)}
function copyComparisonDeclared(){for(const [key,,source] of COMPARISON_FIELDS){if(source&&String(state.comparison[key]??'').trim()==='')state.comparison[key]=state.declared[source]??''}save();renderAll()}
function comparisonRows(c,onlyDeclared=false){const rows=[];for(const [key,label,,digits] of COMPARISON_FIELDS){const declared=num(state.comparison[key]);if(onlyDeclared&&declared===null)continue;state.samples.forEach((sample,i)=>{const measured=key==='efficacy'?c.effs[i]:num(sample[key]);const deviation=declared!==null&&declared!==0&&measured!==null?(measured-declared)/Math.abs(declared)*100:null;rows.push({label,id:sample.id,declared,measured,deviation,digits})})}return rows}
function comparisonTable(rows,report=false){return `<div class="${report?'':'form-table-wrap'}"><table class="${report?'report-table':'form-table'}"><thead><tr><th>Parâmetro</th><th>Amostra</th><th>Declarado</th><th>Encontrado</th><th>Desvio (%)</th></tr></thead><tbody>${rows.map(r=>`<tr><td class="left">${esc(r.label)}</td><td>${esc(r.id)}</td><td>${r.declared===null?'—':fmtFlex(r.declared,r.digits)}</td><td>${r.measured===null?'—':fmtFlex(r.measured,r.digits)}</td><td>${r.deviation===null?'—':(r.deviation>0?'+':'')+fmt(r.deviation,2)}</td></tr>`).join('')}</tbody></table></div>`}
function comparisonPages(c){if(state.comparison.includeReport!=='Sim')return [];const rows=comparisonRows(c,true);if(!rows.length&&!String(state.comparison.notes||'').trim())return [];const pages=[];const n=18;for(let i=0;i<Math.max(rows.length,1);i+=n){pages.push(page(`<h2>17. Verificação complementar de valores declarados${i?' (continuação)':''}</h2><p>Comparação informativa, fora da avaliação de conformidade da Portaria Inmetro nº 62/2022. Desvio relativo em relação ao valor declarado; não há tolerância ou decisão de conformidade nesta seção. —: dado ausente ou desvio não calculável.</p>${rows.length?comparisonTable(rows.slice(i,i+n),true):''}${i+n>=rows.length&&state.comparison.notes?`<h3>Observações</h3><p>${nl(state.comparison.notes)}</p>`:''}`))}return pages}
function renderReport(){syncStandardPhotos();const c=calc();const preview=document.getElementById('comparisonPreview');if(preview)preview.innerHTML=comparisonTable(comparisonRows(c));state.samples.forEach((s,i)=>{const e=document.getElementById('ip-status-'+i);if(e)e.textContent='Resultado: '+ipStatus(s)});let pages=[];pages.push(introPage());pages.push(...samplePhotoPages());pages.push(page(`<h2>3. Resumo dos ensaios</h2>${ipSummaryTable(c)}${summaryTable(c)}`));pages.push(...ipPages(c));pages.push(page(powerTable(c)+pfTable(c)+outTables()));pages.push(page(inputCurrentTable()+harmonicsTable()));pages.push(page(efficiencyTable(c)));pages.push(page(tccTable(c)+criTable()));pages.push(...thermalPages(c));pages.push(page(photoDistReport()));pages.push(page(photoCdlReport()));for(const r of photoRows())if(r.v)pages.push(page(photoCdlDetail(r)));for(const s of state.samples)pages.push(page(photoCurvePage(s)));pages.push(...comparisonPages(c));pages.push(finalPage(c));document.getElementById('reportArea').innerHTML=pages.join('')}
function ensureStoredIesValidation(){/* IES antigo não tem vínculo inequívoco com amostra. Reimportação necessária. */}
function renderAll(rebuild=true){if(rebuild)buildForm();renderReport()}
async function saveJsonAs(payload,filename){
  const blob=new Blob([JSON.stringify(payload,null,2)],{type:'application/json'});
  if(typeof window.showSaveFilePicker==='function'){
    let handle;
    try{
      handle=await window.showSaveFilePicker({suggestedName:filename,types:[{description:'Arquivo JSON',accept:{'application/json':['.json']}}],excludeAcceptAllOption:true,id:'advanced-labs-json'});
    }catch(err){
      if(err.name==='AbortError')return;
      if(err.name!=='SecurityError'&&err.name!=='NotAllowedError'&&err.name!=='NotSupportedError'){
        alert('Não foi possível abrir a janela Salvar como: '+err.message);return;
      }
    }
    if(handle){
      let writer;
      try{writer=await handle.createWritable();await writer.write(blob);await writer.close();return;}
      catch(err){if(writer)try{await writer.abort()}catch(e){}alert('Não foi possível salvar o JSON: '+err.message);return;}
    }
  }
  if(!confirm('Este navegador não disponibilizou a janela Salvar como. Para escolher a pasta, ative nas configurações de Downloads a opção de perguntar onde salvar cada arquivo. Deseja continuar com o download normal?'))return;
  const a=document.createElement('a');const url=URL.createObjectURL(blob);a.href=url;a.download=filename;document.body.appendChild(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(url),1000);
}
function downloadJson(){return saveJsonAs(state,`relatorio_portaria62_${String(state.meta.reportNo||'sem_numero').replace(/\W+/g,'_')}.json`)}
function importJson(ev){const f=ev.target.files[0];if(!f)return;ev.target.value='';const reader=new FileReader();reader.onload=e=>{const previous=state;try{const parsed=JSON.parse(e.target.result);if(parsed?.format==='advanced-labs-tab')throw new Error('Este JSON pertence a uma aba. Use Importar JSON na aba correspondente.');if(!parsed||typeof parsed!=='object'||Array.isArray(parsed)||!parsed.meta||!parsed.sample||!Array.isArray(parsed.samples)||!parsed.samples.length||parsed.samples.some(x=>!x||typeof x!=='object'))throw new Error('Arquivo não contém um relatório válido.');if(!confirm('Importar este JSON substituirá o relatório atualmente aberto. Continuar?'))return;const recoverIes=!Object.hasOwn(parsed.iesValidation||{},'available');state=parsed;if(!Object.hasOwn(state,'branding'))state.branding=previous.branding;migrateState();if(recoverIes)ensureStoredIesValidation();renderAll();save();alert('Relatório JSON importado com sucesso.')}catch(err){state=previous;renderAll();alert('Não foi possível importar o JSON: '+err.message)}};reader.onerror=()=>alert('Não foi possível ler o arquivo JSON.');reader.readAsText(f)}
function downloadWord(){const html=`<!doctype html><html><head><meta charset="utf-8"><title>Relatório ${esc(state.meta.reportNo)}</title><style>${document.querySelector('style').innerHTML}</style></head><body><div class="report-shell">${document.getElementById('reportArea').innerHTML}</div></body></html>`;const blob=new Blob(['\ufeff',html],{type:'application/msword'});const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=`relatorio_${String(state.meta.reportNo||'sem_numero').replace(/\W+/g,'_')}.doc`;a.click();URL.revokeObjectURL(a.href)}

// Tab snapshots have explicit ownership. Sample identifiers are shared references,
// not editable values when clearing/importing a tab; no index-based remapping.
const TAB_NAMES={dados:'Dados',criterios:'Critérios',medicoes:'Medições',harmonicas:'Harmônicas',fotometria:'Fotometria',termico:'Térmico',protecao:'Grau de proteção',comparacao:'Valores declarados',importar:'Importar arquivos',fotos:'Fotos',final:'Final',personalizacao:'Personalização'};
const SAMPLE_FIELDS={protecao:Object.keys(ipDefaults()),termico:Object.keys(thermalDefaults()),dados:['serialNumber','manufacturingDate'],medicoes:['powerMeasured','pfMeasured','voltageOutMeasured','currentOutMeasured','inputCurrentMeasured'],fotometria:['flux','photoPowerMeasured','cctMeasured','criMeasured','distType','distLong','iesResultJson','iesCurveData','iesCurveText','iesCurveCaption'],comparacao:['comparisonThd','comparisonAngle']};
const THERMAL_MANUAL_FIELDS=['tm21','tm21Text','driver','driverText'];
const PHOTO_FIELDS=['distribution','distributionLong','distributionTrans','distributionControl','lightControl','lightControlText','curveText','go2000ReportedClass','go2000ReportedPercent','includeGo2000Diagnostic'];
const cloneTab=x=>JSON.parse(JSON.stringify(x));
const pickTab=(obj,keys)=>Object.fromEntries(keys.map(k=>[k,obj[k]??'']));
const blankTab=obj=>Object.fromEntries(Object.keys(obj).map(k=>[k,'']));
function tabActions(id){return `<div class="tab-actions"><button class="small danger" onclick="clearTab('${id}')">Limpar esta aba</button><button class="small ghost" onclick="downloadTabJson('${id}')">Exportar JSON</button><button class="small ghost" onclick="document.getElementById('tab-json-${id}').click()">Importar JSON</button><input id="tab-json-${id}" type="file" accept=".json,application/json" hidden onchange="importTabJson(event,'${id}')"><div class="mini-note">${id==='dados'?'A quantidade e os identificadores das amostras são preservados ao limpar.':id==='criterios'?'Limpar remove dados declarados e restaura os limites e a observação padrão.':id==='harmonicas'?'Limpar remove medições e restaura os limites padrão por ordem.':id==='importar'?'Os valores já aplicados às outras abas são preservados.':'As ações afetam somente esta aba.'}</div></div>`}
function tabSnapshot(id,source=state){
  const samples=SAMPLE_FIELDS[id]?source.samples.map(x=>({id:x.id,...pickTab(x,SAMPLE_FIELDS[id])})):undefined;
  let data;
  switch(id){
    case 'dados':data={meta:source.meta,lab:source.lab,client:source.client,sample:source.sample,samples};break;
    case 'criterios':{const d=defaultState();data={declared:pickTab(source.declared,Object.keys(d.declared)),criteria:pickTab(source.criteria,Object.keys(d.criteria))};break;}
    case 'medicoes':case 'protecao':data={samples};break;
    case 'termico':data={samples,manual:pickTab(source.manual,THERMAL_MANUAL_FIELDS)};break;
    case 'harmonicas':data={harmonics:source.harmonics,sampleIds:source.samples.map(x=>x.id)};break;
    case 'fotometria':data={samples,manual:pickTab(source.manual,PHOTO_FIELDS),cdlImage:source.cdlImage,iesValidation:source.iesValidation};break;
    case 'comparacao':data={comparison:pickTab(source.comparison,Object.keys(defaultComparison())),samples};break;
    case 'importar':data={imports:source.imports};break;
    case 'fotos':data={images:source.images};break;
    case 'personalizacao':data={branding:source.branding};break;
    case 'final':data={conclusion:source.manual.conclusion,signature:source.signature};break;
    default:throw new Error('Aba desconhecida.');
  }return cloneTab(data);
}
function tabCleared(id){const d=defaultState(),data=tabSnapshot(id);
  if(data.samples)data.samples=data.samples.map(x=>({id:x.id,...blankTab(pickTab(x,SAMPLE_FIELDS[id]))}));
  switch(id){
    case 'dados':for(const k of ['meta','lab','client','sample'])data[k]=blankTab(data[k]);data.sample.quantity=String(state.samples.length);break;
    case 'criterios':data.declared=blankTab(data.declared);data.criteria={...d.criteria,measurementUncertainty:''};break;
    case 'harmonicas':data.harmonics=data.harmonics.map(r=>({order:r.order,limit:harmonicLimits[r.order]??'',values:Object.fromEntries(state.samples.map(x=>[x.id,'']))}));break;
    case 'fotometria':data.manual=blankTab(data.manual);data.manual.includeGo2000Diagnostic='Não';data.cdlImage={caption:'',dataUrl:''};data.iesValidation={available:false,skipRebuild:true};break;
    case 'termico':data.manual=blankTab(data.manual);break;
    case 'comparacao':data.comparison=defaultComparison();break;
    case 'importar':data.imports=cloneTab(d.imports);break;
    case 'fotos':data.images=[];break;
    case 'personalizacao':data.branding={logoDataUrl:''};break;
    case 'final':data.conclusion='';data.signature=blankTab(data.signature);break;
  }return data;
}
function sameSampleIds(ids){const current=state.samples.map(x=>String(x.id));return Array.isArray(ids)&&ids.length===current.length&&new Set(ids.map(String)).size===ids.length&&new Set(current).size===current.length&&ids.every(x=>current.includes(String(x)))}
function validObject(x){return !!x&&typeof x==='object'&&!Array.isArray(x)}
function checkedFields(incoming,template){if(!validObject(incoming))throw new Error('Estrutura de dados inválida.');const out={};for(const k of Object.keys(template)){if(!Object.hasOwn(incoming,k)||!['string','number'].includes(typeof incoming[k])||typeof incoming[k]==='number'&&!Number.isFinite(incoming[k]))throw new Error('Campo inválido ou ausente: '+k);out[k]=incoming[k]}return out}
function applyTabSnapshot(id,data){
  if(!validObject(data))throw new Error('Conteúdo da aba inválido.');
  const next=cloneTab(state),template=tabSnapshot(id);
  const updateFields=(target,incoming,base)=>Object.assign(target,checkedFields(incoming,base));
  if(SAMPLE_FIELDS[id]){
    if(!Array.isArray(data.samples)||data.samples.some(x=>!validObject(x))||!sameSampleIds(data.samples.map(x=>x.id)))throw new Error('Os identificadores e a quantidade de amostras precisam coincidir com o relatório aberto. Ajuste as amostras antes de importar.');
    for(const sample of next.samples){const incoming=data.samples.find(x=>String(x.id)===String(sample.id));updateFields(sample,id==='fotometria'?{photoPowerMeasured:'',distType:'',distLong:'',iesResultJson:'',iesCurveData:'',iesCurveText:'',iesCurveCaption:'',...incoming,iesCurveData:validCurveImage(incoming.iesCurveData)?incoming.iesCurveData:''}:incoming,pickTab(sample,SAMPLE_FIELDS[id]));}
  }
  switch(id){
    case 'dados':for(const k of ['meta','lab','client','sample'])updateFields(next[k],data[k],template[k]);next.sample.quantity=String(next.samples.length);break;
    case 'criterios':if(!validObject(data.declared)||!validObject(data.criteria))throw new Error('Critérios inválidos.');updateFields(next.declared,{distType:'',distLong:'',cdlClass:'',...data.declared},template.declared);updateFields(next.criteria,data.criteria,template.criteria);break;
    case 'medicoes':case 'protecao':break;
    case 'termico':updateFields(next.manual,data.manual,template.manual);break;
    case 'harmonicas':{
      if(!sameSampleIds(data.sampleIds)||!Array.isArray(data.harmonics)||data.harmonics.length!==template.harmonics.length)throw new Error('Amostras ou ordens harmônicas incompatíveis.');
      next.harmonics=template.harmonics.map(r=>{const matching=data.harmonics.filter(x=>validObject(x)&&String(x.order)===String(r.order));if(matching.length!==1)throw new Error('Ordem harmônica ausente ou repetida.');const x=matching[0];return{order:r.order,limit:checkedFields(x,{limit:r.limit}).limit,values:checkedFields(x.values,r.values)}});break;
    }
    case 'fotometria':
      updateFields(next.manual,data.manual,template.manual);next.cdlImage=checkedFields(data.cdlImage,{caption:'',dataUrl:''});
      if(!validObject(data.iesValidation)||typeof data.iesValidation.available!=='boolean')throw new Error('Validação IES inválida.');
      next.iesValidation=cloneTab(data.iesValidation);break;
    case 'comparacao':updateFields(next.comparison,data.comparison,template.comparison);if(!['Sim','Não'].includes(next.comparison.includeReport))throw new Error('Opção de inclusão inválida.');break;
    case 'importar':updateFields(next.imports,data.imports,template.imports);if(next.imports.targetSample!=='auto'&&!next.samples.some(x=>String(x.id)===String(next.imports.targetSample)))next.imports.targetSample='auto';break;
    case 'fotos':if(!Array.isArray(data.images))throw new Error('Lista de fotos inválida.');next.images=data.images.map(x=>{const y=checkedFields(x,{caption:'',dataUrl:''});if(x.kind&&PHOTO_KINDS.includes(x.kind)&&typeof x.sampleId==='string'){y.kind=x.kind;y.sampleId=x.sampleId}return y});syncStandardPhotos(next);break;
    case 'personalizacao':{const logo=checkedFields(data.branding,{logoDataUrl:''}).logoDataUrl;if(logo!==''&&!validLogo(logo))throw new Error('Logo inválida.');next.branding={logoDataUrl:logo};break;}
    case 'final':next.manual.conclusion=checkedFields(data,{conclusion:''}).conclusion;updateFields(next.signature,data.signature,template.signature);break;
    default:throw new Error('Aba desconhecida.');
  }state=next;
}
function commitTabChange(action){const prev=cloneTab(state);try{action();renderAll();save();return true}catch(e){state=prev;renderAll();alert('Não foi possível concluir: '+e.message);return false}}
function clearTab(id){if(confirm('Limpar a aba '+TAB_NAMES[id]+'? As demais abas serão preservadas.'))commitTabChange(()=>applyTabSnapshot(id,tabCleared(id)))}
function clearAllTabs(){if(confirm('Limpar todas as abas do relatório? Os dados atuais serão apagados. Exporte um JSON completo antes, se precisar recuperá-los.'))commitTabChange(()=>{for(const id of Object.keys(TAB_NAMES))if(id!=='personalizacao')applyTabSnapshot(id,tabCleared(id))})}
function downloadTabJson(id){const payload={format:'advanced-labs-tab',version:1,appVersion:'1.3.17',tab:id,data:tabSnapshot(id)};return saveJsonAs(payload,'relatorio_portaria62_'+String(state.meta.reportNo||'sem_numero').replace(/\W+/g,'_')+'_'+id+'.json')}
function importTabJson(ev,id){const f=ev.target.files[0];if(!f)return;ev.target.value='';const reader=new FileReader();reader.onload=e=>{try{const file=JSON.parse(e.target.result);if(file?.format!=='advanced-labs-tab'||file.version!==1)throw new Error('Use um JSON exportado de uma aba nesta versão. Para relatório completo, use Importar JSON completo.');if(file.tab!==id)throw new Error('Este arquivo pertence à aba '+(TAB_NAMES[file.tab]||file.tab)+'.');if(!confirm('Substituir somente a aba '+TAB_NAMES[id]+' pelos dados do JSON?'))return;commitTabChange(()=>applyTabSnapshot(id,file.data))}catch(err){alert('Não foi possível importar o JSON: '+err.message)}};reader.onerror=()=>alert('Não foi possível ler o arquivo JSON.');reader.readAsText(f)}

if(legacyNeedsIes)ensureStoredIesValidation();
renderAll();
</script>
</body>
</html>
