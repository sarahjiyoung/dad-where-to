// ★ 공개 사용이 허용된 TourAPI 일반 인증키(Decoding)를 입력하세요.
const SERVICE_KEY = "e7ddc6a542f3e700a0320693d24452e0d7628774c031b06cbfe4174e51331708";
const BASE = "https://apis.data.go.kr/B551011/KorService2/";
const TOTAL = 10;
const ROWS = 12;
const $ = id => document.getElementById(id);
let pool = [], questions = [], index = 0, score = 0, answered = false;
let activePage = "quiz", pageNo = 1, totalCount = 0, exploreLoaded = false;
let searchParams = {}, listRequest = 0, detailRequest = 0, detailItem = null;
let saved = readSaved();

function readSaved() {
  try {
    const data = JSON.parse(localStorage.getItem("dadWhereSaved") || "[]");
    return Array.isArray(data) ? data.filter(x => x && x.contentid && x.title) : [];
  } catch { return []; }
}
function saveStorage() {
  try { localStorage.setItem("dadWhereSaved", JSON.stringify(saved)); }
  catch { alert("브라우저 저장 공간을 사용할 수 없습니다. 현재 화면에서만 유지됩니다."); }
}
function bestScore() {
  try { return Math.max(0, Math.min(100, Number(localStorage.getItem("dadWhereBest")) || 0)); }
  catch { return 0; }
}
function key() { return $("apiKey").value.trim() || SERVICE_KEY.trim(); }
function message(error) {
  if (error.message === "Failed to fetch") return "API 호출 실패. 네트워크, HTTPS 및 CORS 설정을 확인해주세요.";
  return error.message;
}
async function request(operation, extra) {
  if (!key()) throw new Error("상단에 TourAPI 인증키를 입력해주세요.");
  const query = new URLSearchParams({
    serviceKey: key(), MobileOS: "WEB", MobileApp: "DadWhereTo", _type: "json", ...extra
  });
  const res = await fetch(BASE + operation + "?" + query);
  if (!res.ok) throw new Error("API 호출 오류: " + res.status);
  let data;
  try { data = await res.json(); } catch { throw new Error("API가 JSON을 반환하지 않았습니다. 인증키 및 승인 상태를 확인해주세요."); }
  const header = data.response?.header;
  if (String(header?.resultCode) !== "0000") throw new Error(header?.resultMsg || "TourAPI 응답 오류");
  const raw = data.response?.body?.items?.item;
  return { items: Array.isArray(raw) ? raw : raw ? [raw] : [], total: Number(data.response?.body?.totalCount || 0) };
}
function shuffle(array) {
  const a = [...array];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1)); [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}
function isSaved(item) { return saved.some(x => String(x.contentid) === String(item.contentid)); }
function saveLabel(item) { return isSaved(item) ? "♥ 찜 해제" : "♡ 찜하기"; }
function toggleSave(item) {
  if (!item?.contentid) return;
  if (isSaved(item)) saved = saved.filter(x => String(x.contentid) !== String(item.contentid));
  else saved.push({ contentid:item.contentid, title:item.title, firstimage:item.firstimage || "", addr1:item.addr1 || "", tel:item.tel || "" });
  saveStorage(); $("savedCount").textContent = saved.length;
  if (activePage === "saved") renderSaved();
  if (detailItem) $("detailSave").textContent = saveLabel(detailItem);
  if (questions[index]) $("quizSave").textContent = saveLabel(questions[index]);
  document.querySelectorAll("[data-save-id]").forEach(b => { if (b.dataset.saveId === String(item.contentid)) b.textContent = saveLabel(item); });
}
function mapUrl(item) { return "https://map.naver.com/p/search/" + encodeURIComponent(item.title + " " + (item.addr1 || "")); }
function photoUrl(item) { return (item.firstimage || "").replace(/^http:\/\//, "https://"); }
function updateBest() { $("bestScore").textContent = "나의 최고 기록: " + bestScore() + "점"; }
function setPage(page) {
  activePage = page;
  for (const p of ["quiz", "explore", "saved"]) $(p+"Page").hidden = p !== page;
  document.querySelectorAll(".nav-btn").forEach(btn => {
    const selected = btn.dataset.page === page;
    btn.classList.toggle("active", selected);
    if (selected) btn.setAttribute("aria-current","page"); else btn.removeAttribute("aria-current");
  });
  if (page === "explore" && !exploreLoaded) {
    if (key()) search();
    else $("exploreStatus").textContent = "인증키를 입력한 뒤 검색 버튼을 누르세요.";
  }
  if (page === "saved") renderSaved();
  window.scrollTo({top:0,behavior:"smooth"});
}
async function startGame() {
  $("startBtn").disabled = true;
  $("status").textContent = "관광지 정보를 불러오는 중입니다.";
  try {
    // 실제 TourAPI 이미지가 있는 관광지 목록을 조회
    const {items} = await request("areaBasedList2",{contentTypeId:"12",arrange:"Q",numOfRows:"100",pageNo:"1"});
    pool = [...new Map(items.filter(x => x.firstimage && x.title && x.addr1 && x.contentid).map(x => [x.title,x])).values()];
    if (pool.length < TOTAL) throw new Error("퀴즈를 만들 관광지가 부족합니다.");
    questions = shuffle(pool).slice(0,TOTAL);
    index = 0; score = 0;
    $("startScreen").hidden = true; $("resultScreen").hidden = true; $("gameScreen").hidden = false;
    $("status").textContent = "";
    // 공개된 정답을 미리 보여주지 않도록 다음 재시작 화면에는 별도 이미지 사용
    const cover = pool.find(x => !questions.some(q => q.contentid === x.contentid));
    if (cover) {
      $("coverImage").onload = () => { $("coverImage").hidden = false; document.querySelector(".photo-placeholder").hidden = true; };
      $("coverImage").src = photoUrl(cover);
    }
    showQuestion();
  } catch (e) { $("status").textContent = message(e); }
  finally { $("startBtn").disabled = false; }
}
function showQuestion() {
  const q = questions[index]; answered = false;
  $("questionNumber").textContent = "문제 " + (index+1) + " / " + TOTAL;
  $("score").textContent = score + "점"; $("progress").value = index+1;
  $("feedback").hidden = true; $("nextBtn").hidden = true; $("hint").textContent = ""; $("hintBtn").disabled = false;
  $("imageStatus").textContent = "";
  const options = shuffle([q,...shuffle(pool.filter(x=>x.title!==q.title)).slice(0,3)]);
  $("options").replaceChildren();
  options.forEach(x=>{
    const b = document.createElement("button"); b.className="option"; b.textContent=x.title;
    b.addEventListener("click",()=>checkAnswer(x,b)); $("options").append(b);
  });
  $("tourImage").onerror = () => {
    if (answered) return;
    $("imageStatus").textContent="사진을 불러오지 못했어요. 힌트를 사용하거나 문제를 건너뛰세요.";
    $("nextBtn").hidden=false; $("nextBtn").textContent="문제 건너뛰기";
  };
  $("tourImage").src = photoUrl(q);
}
function checkAnswer(x,b) {
  if (answered) return;
  answered=true; const q=questions[index], correct=x.title===q.title;
  if(correct) score+=10; else b.classList.add("wrong");
  $("answerTitle").textContent = (correct?"정답이에요! ":"정답은 ") + q.title;
  document.querySelectorAll(".option").forEach(btn=>{btn.disabled=true;if(btn.textContent===q.title)btn.classList.add("correct");});
  $("answerAddress").textContent=q.addr1; $("mapLink").href=mapUrl(q); $("quizSave").textContent=saveLabel(q);
  $("hintBtn").disabled=true; $("feedback").hidden=false; $("nextBtn").hidden=false;
  $("score").textContent=score+"점"; $("nextBtn").textContent=index===TOTAL-1?"결과 확인":"다음 문제 →";
}
function showResult(){
  $("gameScreen").hidden=true;$("resultScreen").hidden=false;
  const best=Math.max(bestScore(),score);
  try{localStorage.setItem("dadWhereBest",String(best));}catch{}
  $("finalScore").textContent=score+" / 100점";$("accuracy").textContent="정답률 "+score+"%";
  $("resultBest").textContent="최고 기록 "+best+"점";
  $("resultMessage").textContent=score===100?"우리 가족은 대한민국 여행 전문가!":score>=70?"멋진 여행 탐험가네요!":"우리 가족의 다음 여행지를 더 찾아봐요!";
}
// 보조 기능: 서버 측 지역·유형·키워드 검색 및 페이지 이동
async function search(newSearch=true){
  if(newSearch){
    pageNo=1;searchParams={};
    if($("region").value)searchParams.lDongRegnCd=$("region").value;
    if($("category").value)searchParams.contentTypeId=$("category").value;
    if($("keyword").value.trim())searchParams.keyword=$("keyword").value.trim();
  }
  const serial=++listRequest;
  $("searchBtn").disabled=true;$("pagination").hidden=true;
  $("exploreStatus").textContent="TourAPI 관광 정보를 불러오는 중입니다.";
  $("exploreCards").replaceChildren();
  try {
    const op=searchParams.keyword?"searchKeyword2":"areaBasedList2";
    const result=await request(op,{...searchParams,numOfRows:String(ROWS),pageNo:String(pageNo),arrange:"A"});
    if(serial!==listRequest)return;
    totalCount=result.total;exploreLoaded=true;
    renderCards($("exploreCards"),result.items);
    $("exploreStatus").textContent=result.items.length?"관광 정보 "+totalCount+"건":"검색 결과가 없어요. 조건을 바꾸어 검색해보세요.";
    const max=Math.max(1,Math.ceil(totalCount/ROWS));$("pagination").hidden=max<=1;
    $("pageLabel").textContent=pageNo+" / "+max;$("prevPage").disabled=pageNo<=1;$("nextPage").disabled=pageNo>=max;
  }catch(e){if(serial===listRequest){$("exploreStatus").textContent=message(e);exploreLoaded=false;}}
  finally{if(serial===listRequest)$("searchBtn").disabled=false;}
}
function renderCards(container,items){
  container.replaceChildren();
  items.forEach(item=>{
    const card=document.createElement("article");card.className="card";
    const placeholder=document.createElement("div");placeholder.className="card-placeholder";placeholder.textContent="사진 정보 없음";
    if(item.firstimage){
      const img=document.createElement("img");img.className="card-img";img.alt=item.title;img.loading="lazy";img.src=photoUrl(item);
      img.onerror=()=>img.replaceWith(placeholder);card.append(img);
    } else card.append(placeholder);
    const body=document.createElement("div");body.className="card-body";
    const h=document.createElement("h2");h.textContent=item.title||"관광지";
    const addr=document.createElement("p");addr.textContent=item.addr1||"주소 정보 없음";
    const actions=document.createElement("div");actions.className="actions";
    const detail=document.createElement("button");detail.className="secondary";detail.textContent="상세 정보";detail.onclick=()=>openDetail(item);
    const save=document.createElement("button");save.className="secondary";save.dataset.saveId=String(item.contentid);save.textContent=saveLabel(item);save.onclick=()=>toggleSave(item);
    actions.append(detail,save);body.append(h,addr,actions);card.append(body);container.append(card);
  });
}
function renderSaved(){
  $("savedStatus").textContent=saved.length?"저장된 여행지 "+saved.length+"곳":"아직 찜한 여행지가 없어요. 퀴즈 또는 여행지 탐색에서 찜해보세요.";
  renderCards($("savedCards"),saved);
}
async function openDetail(item){
  const serial=++detailRequest;detailItem=item;
  $("detailTitle").textContent=item.title;$("detailAddress").textContent=item.addr1||"주소 정보 없음";
  $("detailTel").textContent=item.tel||"";$("detailMap").href=mapUrl(item);$("detailSave").textContent=saveLabel(item);
  $("detailImage").hidden=!item.firstimage;$("detailImage").onerror=()=>$("detailImage").hidden=true;
  if(item.firstimage)$("detailImage").src=photoUrl(item);
  $("detailOverview").textContent="관광지 상세 정보를 불러오는 중입니다.";
  if(!$("detailDialog").open)$("detailDialog").showModal();
  try{
    const result=await request("detailCommon2",{contentId:String(item.contentid),defaultYN:"Y",overviewYN:"Y"});
    if(serial!==detailRequest)return;
    const detail=result.items[0];
    if(detail?.overview){
      // API에 포함된 HTML 태그는 실행하지 않고 텍스트만 표시
      const parsed=new DOMParser().parseFromString(detail.overview,"text/html");
      $("detailOverview").textContent=parsed.body.textContent.trim()||"상세 소개 정보가 없습니다.";
    }else $("detailOverview").textContent="상세 소개 정보가 없습니다.";
    if(detail?.tel)$("detailTel").textContent=detail.tel;
  }catch(e){if(serial===detailRequest)$("detailOverview").textContent="상세 조회 실패: "+message(e);}
}
document.querySelectorAll("[data-page]").forEach(b=>b.addEventListener("click",()=>setPage(b.dataset.page)));
document.querySelector(".brand").addEventListener("click", e => {
    e.preventDefault();
    goHome();
});$("goExplore").onclick=$("resultExplore").onclick=()=>setPage("explore");
$("startBtn").onclick=startGame;$("quizSave").onclick=()=>toggleSave(questions[index]);
$("nextBtn").onclick=()=>{index++;if(index<TOTAL)showQuestion();else showResult();};
$("hintBtn").onclick=()=>{$("hint").textContent="📍 "+questions[index].addr1.trim().split(/\s+/).slice(0,2).join(" ");$("hintBtn").disabled=true;};
$("restartBtn").onclick=()=>{$("resultScreen").hidden=true;$("startScreen").hidden=false;updateBest();};
$("searchForm").onsubmit=e=>{e.preventDefault();search();};
$("prevPage").onclick=()=>{if(pageNo>1){pageNo--;search(false);}};
$("nextPage").onclick=()=>{if(pageNo<Math.ceil(totalCount/ROWS)){pageNo++;search(false);}};
$("detailSave").onclick=()=>toggleSave(detailItem);
$("keyArea").hidden=!!SERVICE_KEY.trim();$("savedCount").textContent=saved.length;updateBest();

function goHome() {

    if (!$("gameScreen").hidden) {

        const confirmed = confirm(
            "메인 화면으로 돌아가시겠습니까?\n현재 퀴즈 진행 기록은 초기화됩니다."
        );

        if (!confirmed) return;
    }

    $("gameScreen").hidden = true;
    $("resultScreen").hidden = true;
    $("startScreen").hidden = false;

    setPage("quiz");
    updateBest();
}

$("homeBtn").addEventListener("click", goHome);
