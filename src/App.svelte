<script>
  import html2canvas from 'html2canvas';

  let 오버레이불투명도 = $state(50);
  let 소제목불투명도 = $state(60);
  let 제목글씨크기 = $state(50);
  let 소제목글씨크기 = $state(50);
  let 카테고리글씨크기 = $state(50);
  let 배경이미지크기 = $state(0);
  let 배경이미지가로위치 = $state(0);
  let 배경이미지세로위치 = $state(0);

  let 카테고리 = $state('NEW POST')
  let 제목 = $state('블로그 썸네일 디자인')
  let 소제목 = $state('눈길을 사로잡는 블로그 썸네일!');

  let preview = $state();
  let renderBox = $state();

  let fileSelect = $state();
  let files = $state();

  let startRender = $state(false);

  let backgroundEle = $state();

  let overlayType = $state(0);
  let bgImage = $state();

  let transparentBg = $state();

  let compensation = $state(false);

  function render () {
    renderBox.innerHTML = '';
    startRender = true;
    setTimeout(async ()=>{
      let canvas = await html2canvas(preview, {
        width: 2000,
        height: 2000,
        x: 0,
        y: 0,
        windowHeight: 2000,
        windowWidth: 2000,
        backgroundColor: null,
        scale: 0.5
      });
      renderBox.appendChild(canvas);
      startRender = false;
    }, 500); 
  }

  function putBg () {
    const file = files[0];
    console.log(file);
    const reader = new FileReader();
    reader.readAsDataURL(file);
    const readerFunc = () =>{
      bgImage = reader.result;
      reader.removeEventListener('load',readerFunc);
    }
    reader.addEventListener('load', readerFunc);
  }
</script>
<main class="flex gap-4 p-4">
  <div class="content-wrapper">
    <div class:rendering={startRender} class="content-preview">
      <div class="data relative text-[64px] subpixel-antialiased" class:renderingRendering={startRender} bind:this={preview}>
        <div class="contents absolute h-full w-full top-0 left-0 flex flex-col justify-end !p-48 text-[#fff] z-3 gap-[0.5em]">
          <div style="--size: {카테고리글씨크기*0.02}" class="category max-w-3/4 font-bold mb-[0.8em]">
            <span class:compensation class="!px-[1em] !pt-[calc(0.5em_-_calc(var(--compensation,0)_*_1px))] !pb-[calc(0.5em_+_calc(var(--compensation,0)_*_1px))] rounded-full border-8 whitespace-nowrap overflow-hidden max-w-1/1 inline-block">{@html 카테고리||"&nbsp;"}</span>
          </div>
          <div style="--size: {제목글씨크기*0.02}" class="title">
            <span class="text-[4em] font-extrabold leading-[1em] break-keep wrap-break-word">{@html 제목.replaceAll('\n', '<br />')||"&nbsp;"}</span>
          </div>
          <div class="subtitle font-extralight" style="--size: {소제목글씨크기*0.02}; --transparacy: {소제목불투명도 * 0.01}">
            {@html 소제목.replaceAll('\n', '<br />')||"&nbsp;"}
          </div>
        </div>
        <div class="overlay absolute w-full h-full z-2" class:radial={overlayType == 2} class:simple={overlayType == 0} class:linear={overlayType == 1} style="--transparacy: {오버레이불투명도 * 0.01}">
        </div>
        <div class="background absolute z-1 w-full h-full top-0 left-0" style="
          {bgImage?`background-image: url(${bgImage})`:''};
          {배경이미지크기?`--bg-size:${배경이미지크기*2}%`:''};
          {배경이미지가로위치?`--bg-x:${배경이미지가로위치}%`:''};
          {배경이미지세로위치?`--bg-y:${배경이미지세로위치}%`:''};
        " bind:this={backgroundEle}>
        </div>
        <div class="transparent absolute z-0 w-full h-full top-0 left-0" class:renderingRendering={startRender}>
        </div>
      </div>
      <div class="rendered" bind:this={renderBox}>
      </div>
    </div>
  </div>
  <div class="controller grow" data-theme="light">
    <div class="mb-4">
      <label for="background" class="!d-btn !d-btn-lg !d-btn-secondary">배경이미지 불러오기</label>
      <input type="file" name="background" id="background" class="hidden" bind:files bind:this={fileSelect} onchange={putBg}>
      <button class="!d-btn !d-btn-lg !d-btn-primary" onclick={render}>렌더링</button>
    </div>
    <div class="flex gap-4 !w-full justify-stretch">
      <div class="mb-4 grow">
        <p class="mb-2"><label for="category" class="text-xl font-bold">카테고리</label></p>
        <p><input name="category" id="category" class="!d-input !d-input-primary !w-full" bind:value={카테고리}></p>
      </div>
      <div class="mb-4">
        <p class="mb-2 text-xl font-bold">&nbsp;</p>
        <div class="flex items-center gap-2">
          <label for="compensation" class="">카테고리 여백보정</label><input id="compensation" type="checkbox" class="!d-checkbox !d-checkbox-primary" bind:checked={compensation} />
        </div>
      </div>
    </div>
    <div class="mb-4">
      <p class="mb-2"><label for="title" class="text-xl font-bold">제목</label></p>
      <p><textarea name="title" id="title" class="!d-textarea !d-textarea-primary !w-full" bind:value={제목}></textarea></p>
    </div>
    <div class="mb-4">
      <p class="mb-2"><label for="subtitle" class="text-xl font-bold">소제목</label></p>
      <p><textarea name="subtitle" id="subtitle" class="!d-textarea !d-textarea-primary !w-full" bind:value={소제목}></textarea></p>
    </div>
    <div class="flex gap-4">
      <div class="mb-4 grow">
        <p class="mb-2"><label for="overlay_opacity" class="text-xl font-bold">오버레이 불투명도</label></p>
        <p><input id="overlay_opacity" type="range" min="0" max="100" bind:value={오버레이불투명도} class="!d-range !d-range-primary !w-full" /></p>
      </div>
      <div class="mb-4">
        <p class="mb-2 text-xl font-bold">오버레이 타입</p>
        <div class="flex px-4 gap-4">
          <div>
            <input id="simple" name="overlay" type="radio" class="!d-radio !d-radio-primary" checked onclick={()=>overlayType=0}>
            <label for="simple">심플</label>
          </div>
          <div>
            <input id="linear" name="overlay" type="radio" class="!d-radio !d-radio-primary" onclick={()=>overlayType=1}>
            <label for="linear">선형</label>
          </div>
          <div>
            <input id="radial" name="overlay" type="radio" class="!d-radio !d-radio-primary" onclick={()=>overlayType=2}>
            <label for="radial">방사형</label>
          </div>
        </div>
      </div>
    </div>
    <div class="mb-4">
      <p class="mb-2"><label for="subtitle_opacity" class="text-xl font-bold">부제목 불투명도</label></p>
      <p><input id="subtitle_opacity" type="range" min="0" max="100" bind:value={소제목불투명도} class="!d-range !d-range-primary !w-full" /></p>
    </div>
    <div class="flex gap-4 !w-full justify-stretch">
      <div class="mb-4 grow">
        <p class="mb-2"><label for="cate_size" class="text-xl font-bold">카테고리 글씨 크기</label></p>
        <p><input id="cate_size" type="range" min="0" step="10" max="100" bind:value={카테고리글씨크기} class="!d-range !d-range-primary !w-full" /></p>
      </div>
      <div class="mb-4 grow">
        <p class="mb-2"><label for="title_size" class="text-xl font-bold">제목 글씨 크기</label></p>
        <p><input id="title_size" type="range" min="0" step="10" max="100" bind:value={제목글씨크기} class="!d-range !d-range-primary !w-full" /></p>
      </div>
      <div class="mb-4 grow">
        <p class="mb-2"><label for="subtitle_size" class="text-xl font-bold">소제목 글씨 크기</label></p>
        <p><input id="subtitle_size" type="range" min="0" step="10" max="100" bind:value={소제목글씨크기} class="!d-range !d-range-primary !w-full" /></p>
      </div>
    </div>
    <div class="flex gap-4 !w-full justify-stretch">
      <div class="mb-4 grow">
        <p class="mb-2"><label for="bg_size" class="text-xl font-bold">배경이미지 크기</label></p>
        <p><input id="bg_size" type="range" min="0" max="100" bind:value={배경이미지크기} class="!d-range !d-range-primary !w-full" /></p>
      </div>
      <div class="mb-4 grow">
        <p class="mb-2"><label for="bg_x" class="text-xl font-bold">배경이미지 가로 위치</label></p>
        <p><input id="bg_x" type="range" min="0" max="100" bind:value={배경이미지가로위치} class="!d-range !d-range-primary !w-full" /></p>
      </div>
      <div class="mb-4 grow">
        <p class="mb-2"><label for="bg_y" class="text-xl font-bold">배경이미지 세로 위치</label></p>
        <p><input id="bg_y" type="range" min="0" max="100" bind:value={배경이미지세로위치} class="!d-range !d-range-primary !w-full" /></p>
      </div>
    </div>
  </div>
</main>
<style>
  .content-wrapper {
    width: 500px;
    height: 1000px;
  }
  .content-preview {
    transform: scale(0.25);
    transform-origin: 0 0;
  }
  .content-preview.rendering {
    transform: scale(1);
  }
  .data {
    width: 2000px;
    height: 2000px;
    background-color: #eeeeee; /* Base color for squares */
    font-family: Suit;
  }
  .data.renderingRendering {
    background-color: transparent;
  }
  .overlay.simple {
    background-color: black;
    opacity: var(--transparacy, 0.5);
  }
  .overlay.linear {
    background-image: linear-gradient(0deg, rgba(0,0,0,calc(var(--transparacy, 0.5) * 1.1)), rgba(0,0,0,calc(var(--transparacy, 0.5) * 0.5)) 50%);
    opacity: calc(var(--transparacy, 0.5) * 1.75);
  }
  .overlay.radial {
    background-image:
      radial-gradient(circle at 10% 90%, rgba(0,0,0,calc(var(--transparacy, 0.5) * 1.1)) 20%, rgba(0,0,0,calc(var(--transparacy, 0.5) * 0.15)) 60%),
      radial-gradient(circle at 50% 90%, rgba(0,0,0,calc(var(--transparacy, 0.5) * 1.1)) 20%, rgba(0,0,0,calc(var(--transparacy, 0.5) * 0.15)) 60%);
    opacity: calc(var(--transparacy, 0.5) * 2);
  }
  .category {
    font-size: calc(0.9em * var(--size,1));
  }
  .title {
    font-family: Paperozi;
    font-size: calc(1em * var(--size,1));
  }
  .subtitle {
    opacity: var(--transparacy, 0.75);
    font-size: calc(1.25em * var(--size,1));
    line-height: 1.2
  }
  .background {
    background-size: var(--bg-size, cover);
    background-position-x: var(--bg-x, 0%);
    background-position-y: var(--bg-y, 0%);
  }
  .transparent {
    background-image: 
        linear-gradient(45deg, #000 25%, transparent 25%),
        linear-gradient(-45deg, #000 25%, transparent 25%),
        linear-gradient(45deg, transparent 75%, #000 75%),
        linear-gradient(-45deg, transparent 75%, #000 75%);
    background-size: 100px 100px; /* Size of each square */
    background-position: 0 0, 0 50px, 50px -50px, -50px 0; /* Adjust positioning */
    opacity: 0.1
  }
  .transparent.renderingRendering {
    opacity: 0;
  }
  .contents {
    padding: calc(var(--spacing) * 48);
  }
  .compensation {
    --compensation: 7;
  }
  .rendered {
    width: 2000px;
    height: 2000px;
  }
</style>