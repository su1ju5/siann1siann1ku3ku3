# siann1siann1ku3ku3
// 偵測瀏覽器相容的錄音格式（同時支援 iOS Safari 與 Android Chrome）
  function getSupportedAudioConfig() {
    const candidates = [
      { mimeType: "audio/mp4", ext: "m4a" },
      { mimeType: "audio/webm;codecs=opus", ext: "webm" },
      { mimeType: "audio/webm", ext: "webm" },
      { mimeType: "audio/ogg;codecs=opus", ext: "ogg" }
    ];
    if (typeof MediaRecorder !== "undefined" && typeof MediaRecorder.isTypeSupported === "function") {
      for (const item of candidates) {
        if (MediaRecorder.isTypeSupported(item.mimeType)) {
          return item;
        }
      }
    }
    return { mimeType: "", ext: "m4a" };
  }

  btnStart.addEventListener("click", async () => {
    try {
      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        statusMsg.textContent = "這个瀏覽器無支援錄音，請改用 HTTPS 網址或 Safari / Chrome 開啟！";
        return;
      }

      const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
      const audioConfig = getSupportedAudioConfig();
      const options = audioConfig.mimeType ? { mimeType: audioConfig.mimeType } : undefined;

      mediaRecorder = options ? new MediaRecorder(stream, options) : new MediaRecorder(stream);
      audioChunks = [];

      mediaRecorder.ondataavailable = (e) => {
        if (e.data && e.data.size > 0) audioChunks.push(e.data);
      };

      mediaRecorder.onstop = () => {
        const finalMime = mediaRecorder.mimeType || audioConfig.mimeType || "audio/mp4";
        const ext = finalMime.includes("webm") ? "webm" : (finalMime.includes("ogg") ? "ogg" : "m4a");
        const blob = new Blob(audioChunks, { type: finalMime });
        const url = URL.createObjectURL(blob);
        addRecordItem(SCRIPTS[currentIdx].title, url, ext);
        stream.getTracks().forEach(track => track.stop());
      };

      mediaRecorder.start(200);
      btnStart.disabled = true;
      btnStop.disabled = false;
      statusMsg.innerHTML = '<span class="recording-dot"></span>當咧錄音……大聲講出來！毋驚見笑！';
    } catch (err) {
      statusMsg.textContent = "無法度錄音，請確認是 HTTPS 網址，而且 mài-khù 權限有開喔！";
    }
  });

  btnStop.addEventListener("click", () => {
    if (mediaRecorder && mediaRecorder.state !== "inactive") {
      mediaRecorder.stop();
      btnStart.disabled = false;
      btnStop.disabled = true;
      statusMsg.textContent = "好勢矣！下跤會當重播聽看覓，嘛會當閣重錄一擺。";
    }
  });

  function addRecordItem(title, url, ext) {
    if (emptyHint) emptyHint.remove();
    const li = document.createElement("li");
    li.className = "record-item";
    const timeStr = new Date().toLocaleTimeString("zh-TW", { hour: "2-digit", minute: "2-digit" });
    const fileName = `taigi-dub-${Date.now()}.${ext}`;
    li.innerHTML = `
      <div>
        <strong>${title}</strong>
        <div style="font-size:0.85rem; color:#6e6259;">錄音時間：${timeStr}</div>
      </div>
      <audio controls playsinline src="${url}"></audio>
      <a class="download-link" href="${url}" download="${fileName}">掠落來（下載）</a>
    `;
    recordList.prepend(li);
  }
