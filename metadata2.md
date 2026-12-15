# Kantai3D Patch Metadata v2

Unified patch definition for both PC (`poi-plugin-kantai3d`) and Android (`GotoBrowser`).

Format rules:
- Each `## patch: <id>` section contains one `regex` fenced block (pattern) and one `js` fenced block (replacement).
- Capture groups in replacements use `{{1}}`, `{{2}}`, ... (substituted literally so `$` and `\` never need engine-specific escaping).
- Any `## append` section contains `js` fenced block(s) concatenated verbatim to the end of `main.js`.

## patch: A
Capture the in-game sound options container instance.

```regex
(constructor\(\)\{(?:(?:const|let|var) [^;=]{1,40}=[^;=]{1,40};)?super\(\),)((?:this\[[^\]]{1,40}\]=new PIXI\[\([^\]]{1,40}\)\]\(\),)*this\[[^\]]{1,40}\]=new [^;=]{0,80},this\[[^\]]{1,40}\]\[[^\]]{1,40}\]\[[^\]]{1,40}\]\((?:0x4f|79),(?:0xa4|164)\),)
```

```js
{{1}}window.sound_options = this,{{2}}
```

## patch: B
Add Kantai3D toggle controls and labels inside the sound options panel.

```regex
(=new )([^,;=]{0,20})(,[^,;=]{0,70}\((0x5a|90),(0x18e|398)\),)
```

```js
{{1}}{{2}}{{3}}
window.__k3d.createOptionsUI(window.sound_options, () => new {{2}}),
```

## patch: C
Initialize Kantai3D toggle controls when options open.

```regex
(\((0x26|38),(0x18e|398)\),this[^,;=]{0,60}\((0xc6|198),(0x18e|398)\),)
```

```js
{{1}}
window.__k3d.initOptionsUI(this),
```

## patch: D
Dispose Kantai3D toggle controls when options close.

```regex
(\{(?:(?:const|let|var) [^;=]{1,40}=[^;=]{1,40};)?this\[[^\]]{1,40}\]\(\),([^;=]{0,90}\(\),this[^=]{0,90}=null){11})([^,])
```

```js
{{1}};
window.__k3d.disposeOptionsUI(this); {{3}}
```

## patch: E
Persist Kantai3D toggle values when saving options.

```regex
(,'skin_id':this\[[^{]{0,90}\]\};)
```

```js
{{1}}
window.__k3d.saveOptions(this._sound);
```

## patch: F
Restore Kantai3D toggle values when loading options.

```regex
((null==this[^,;=]{0,40}&&\(this[^,;=]{0,40}=[^,;=]{0,70}\),this[^,;=]{0,40}=[^,;=]{0,70},){2})
```

```js
{{1}}
window.__k3d.loadOptions(this),
```

## patch: G
Capture the secretary ship full CG asset path.

```regex
(return _.{0,599}\(0(x0)?,parseInt\([^,;=]{0,20}\)\)\))
```

```js

return window.displacementPath = (function () {
{{1}}
})();

```

## patch: H
Capture the PIXI application instance.

```regex
(antialias.{0,90})(new PIXI[^,;=]{0,20}\([^,;=]{0,70},[^,;=]{0,60},[^,;=]{0,20}\);)
```

```js
{{1}}
window.pixiApp = {{2}}
```

## patch: I
Capture secretary positioning offsets (`charar` and `charal`).

```regex
(_0x[0-9a-f]{2,8})(=_0x[0-9a-f]{2,8}\[[^\]]{1,50}\]\[[^\]]{1,50}\]\(_0x[0-9a-f]{2,8}\),[\s\S]{1,1600}?\((?:0x1eb,-0x58|491,-88)\);(?:(?:const|let|var) )?_0x[0-9a-f]{2,8}=)
```

```js

{{1}} = window.charar {{2}} window.charal = 
```

## patch: J
Hook Home Port secretary setup to attach the 3D depth filter and jiggle mesh.

```regex
(/0x2.{0,99}/0x2,[^,;=]{0,99})(=.{0,999}-(0x58|88)[^;]{0,200};?)(\})
```

```js

{{1}} = window.charah {{2}}
window.__k3d.onPortChara(this._chara);
{{4}}
```

## patch: K
Capture secretary breathing phase (`charasin`) and keep filter texture scale updated.

```regex
(=Math[^,;=]{0,40},[^,;=]{0,30}=(0x)?1\+(0)?\.012[^,;=]{0,10}\*\(.{0,29}\);this[^,;=]{0,90}\([^,;=]{0,90}\),this(\.y|\['y'\])=this[^,;=]{0,20}-1.5\*[^,;=]{0,40}\*1.8;?)
```

```js
 = window.charasin {{1}} ;
if (window.displacementFilter) window.displacementFilter.uniforms.textureScale = this.scale.x;
```

## append
Unified Kantai3D runtime (options UI, depth map loader, DepthPerspectiveFilter shader, mouse/gyro parallax, and jiggle physics).

```js
;(() => {
  'use strict';

  const SHIP_CG_REGEX = /resources\/ship\/full[_dmg]*\/([0-9]*)_([0-9_a-z]*).png(\?version=)?([0-9]*)/g;

  function getConfig() {
    const external = window.__k3dConfig || {};
    const isGoto =
      external.platform === 'goto' ||
      (external.platform == null && typeof window.kantai3dInterface !== 'undefined');
    const enableFpsToggle =
      typeof external.enableFpsToggle === 'boolean' ? external.enableFpsToggle : !isGoto;
    const defaultText1 = enableFpsToggle
      ? '120 FPS\n\nKantai3D V5.0\n\nCurrent CG 3D'
      : 'Kantai3D v5.0\n\nCurrent CG 3D';
    const defaultText2 =
      'Toggle 3D for the latest CG\n' +
      '(ID: {{cgId}}).\n' +
      'Turn off to disable 3D for\n' +
      'this CG only.\n\n' +
      'Changes apply immediately.';

    return {
      isGoto,
      enableFpsToggle,
      text1: external.text1 || defaultText1,
      text2: external.text2 || defaultText2
    };
  }

  function getPref(key) {
    if (getConfig().isGoto) {
      return window[key] !== false;
    }
    return localStorage.getItem('kantai3d.' + key) != 'false';
  }

  function setPref(key, value) {
    if (getConfig().isGoto) {
      window[key] = value;
    } else {
      localStorage.setItem('kantai3d.' + key, value);
    }
  }

  const DISABLED_CG_STORAGE_KEY = 'kantai3d.disabledCgIds';

  function extractCgId(path) {
    if (!path) return null;
    const match = /resources\/ship\/full[_dmg]*\/([0-9]+_[0-9]+)/.exec(path);
    if (match) return match[1];
    const fallback = /resources\/ship\/full[_dmg]*\/([^/.?]+)/.exec(path);
    return fallback ? fallback[1] : null;
  }

  function getDisabledCgIds() {
    let raw = '';
    try {
      raw = localStorage.getItem(DISABLED_CG_STORAGE_KEY) || '';
    } catch (e) {
      raw = window.__k3dDisabledCgIds || '';
    }
    if (!raw) return [];
    return raw
      .split(',')
      .map((s) => s.trim())
      .filter((s) => s.length > 0);
  }

  function saveDisabledCgIds(ids) {
    const unique = Array.from(new Set(ids.filter((s) => s && s.length > 0)));
    const csv = unique.join(',');
    window.__k3dDisabledCgIds = csv;
    try {
      localStorage.setItem(DISABLED_CG_STORAGE_KEY, csv);
    } catch (e) {}
  }

  function isCgDisabled(cgId) {
    if (!cgId) return false;
    return getDisabledCgIds().indexOf(cgId) !== -1;
  }

  function setCgDisabled(cgId, disabled) {
    if (!cgId) return;
    const list = getDisabledCgIds().filter((id) => id !== cgId);
    if (disabled) {
      list.push(cgId);
    }
    saveDisabledCgIds(list);
  }

  function formatText2(template) {
    return String(template || '').replace(/\{\{cgId\}\}/g, window.currentCgId || '-');
  }

  function createOptionsUI(soundOptions, createToggle) {
    const cfg = getConfig();
    if (cfg.enableFpsToggle) {
      soundOptions._toggle120 = createToggle();
      soundOptions._toggle120.position.set(-120, 85);
    }
    soundOptions._toggle3d = createToggle();
    soundOptions._toggle3d.position.set(-120, 150);
    soundOptions._toggle3d_cg = createToggle();
    soundOptions._toggle3d_cg.position.set(-120, 215);

    soundOptions._toggle3d_text = new PIXI.Text(
      cfg.text1,
      new PIXI.TextStyle({ fontFamily: 'Georgia', fontSize: 28, fill: '#ffffff' })
    );
    soundOptions._toggle3d_text.position.set(-360, cfg.enableFpsToggle ? 88 : 150);

    soundOptions._toggle3d_cg_text = new PIXI.Text(
      formatText2(cfg.text2),
      new PIXI.TextStyle({ fontFamily: 'Georgia', fontSize: 18, fill: '#ffffff' })
    );
    soundOptions._toggle3d_cg_text.position.set(-360, 290);

    soundOptions._toggle3d_bg = new PIXI.Graphics();
    soundOptions._toggle3d_bg
      .beginFill(0x202020, 0.8)
      .lineStyle(2, 0xd1b44b, 0.8)
      .drawRect(7 - 373 - 15, 56, 373, 413);

    soundOptions.addChild(soundOptions._toggle3d_bg);
    if (cfg.enableFpsToggle) {
      soundOptions.addChild(soundOptions._toggle120);
    }
    soundOptions.addChild(soundOptions._toggle3d);
    soundOptions.addChild(soundOptions._toggle3d_cg);
    soundOptions.addChild(soundOptions._toggle3d_text);
    soundOptions.addChild(soundOptions._toggle3d_cg_text);
  }

  function initOptionsUI(soundOptions) {
    if (soundOptions._toggle120) {
      soundOptions._toggle120.initialize();
    }
    soundOptions._toggle3d.initialize();
    soundOptions._toggle3d_cg.initialize();
  }

  function disposeOptionsUI(soundOptions) {
    if (soundOptions._toggle120) {
      soundOptions._toggle120.dispose();
      soundOptions._toggle120 = null;
    }
    soundOptions._toggle3d.dispose();
    soundOptions._toggle3d = null;
    soundOptions._toggle3d_cg.dispose();
    soundOptions._toggle3d_cg = null;
  }

  function saveOptions(sound) {
    const target = sound || window.sound_options;
    if (!target) return;
    const cfg = getConfig();
    if (cfg.enableFpsToggle && target._toggle120) {
      setPref('is120Enabled', target._toggle120.value);
    }
    setPref('isDepthEnabled', target._toggle3d.value);
    if (window.currentCgId && target._toggle3d_cg) {
      setCgDisabled(window.currentCgId, !target._toggle3d_cg.value);
    }
    syncCurrentChara3D();
    if (cfg.enableFpsToggle) {
      console.log(localStorage.getItem('kantai3d.is120Enabled'));
      createjs.Ticker.setFPS(getPref('is120Enabled') ? 120 : 60);
    }
  }

  function loadOptions(soundOptions) {
    const cfg = getConfig();
    if (cfg.enableFpsToggle && soundOptions._toggle120) {
      soundOptions._toggle120.value = getPref('is120Enabled');
    }
    soundOptions._toggle3d.value = getPref('isDepthEnabled');
    soundOptions._toggle3d_cg.value = !isCgDisabled(window.currentCgId);
    if (soundOptions._toggle3d_cg_text) {
      soundOptions._toggle3d_cg_text.text = formatText2(cfg.text2);
    }
    if (cfg.enableFpsToggle) {
      console.log(createjs.Ticker.timingMode);
      console.log(createjs.Ticker.framerate);
    }
  }

  function applyLoadedDepthMap(cgId) {
    window.currentLoadedCgId = cgId || null;
    if (window.displacementSprite && window.displacementSprite.texture && window.displacementSprite.texture.baseTexture) {
      window.displacementSprite.texture.baseTexture.scaleMode = PIXI.SCALE_MODES.NEAREST;
    }
    window.displacementFilter.uniforms.displacementMap = window.displacementSprite.texture;
    window.displacementFilter.uniforms.scale = 1.0;
    window.displacementFilter.uniforms.focus = 0.5;
    window.displacementFilter.uniforms.offset = [0.0, 0.0];
    window.currentChara.filters = [window.displacementFilter];
    window.currentChara.addChild(window.displacementSprite);

    window.mousex1 = null;
    window.mousey1 = null;
    prepareJiggle(window.currentChara.texture, window.displacementSprite.texture);
    window.displacementFilter.uniforms.displacementMap =
      window.hasJiggle && window.jiggledDepthMapRT
        ? window.jiggledDepthMapRT.texture
        : (window.maskedDepthTex || window.displacementSprite.texture);
  }

  function loadDepthUrl(url, targetChara, cgId) {
    window.displacementSprite = PIXI.Sprite.fromImage(url);
    window.displacementFilter = PIXI.DepthPerspectiveFilter;

    window.displacementFilter.uniforms.textureSize = {
      0: targetChara.texture.width,
      1: targetChara.texture.height
    };

    window.displacementSprite.visible = false;
    window.displacementFilter.padding = 150;
    window.currentChara = targetChara;

    if (window.displacementSprite.width != 1) {
      console.log('The depth map for this secretary is already loaded.');
      applyLoadedDepthMap(cgId);
    } else {
      // The depth map is not loaded yet, and may not exist on server at all.
      // Disable the filter first.
      targetChara.filters = [];
      window.currentChara.filters = [];

      window.displacementSprite.texture.baseTexture.on('loaded', function () {
        console.log('The depth map for this secretary is now loaded.');
        if (
          window.currentChara !== targetChara ||
          (cgId && window.currentCgId && window.currentCgId !== cgId) ||
          !getPref('isDepthEnabled') ||
          isCgDisabled(cgId)
        ) {
          return;
        }
        applyLoadedDepthMap(cgId);
      });

      window.displacementSprite.texture.baseTexture.on('error', function () {
        console.log(
          'The depth map for this secretary is not available. Please visit https://github.com/laplamgor/kantai3d to report the issue.'
        );
      });
    }
  }

  function syncCurrentChara3D() {
    if (!window.currentChara) return;
    if (!getPref('isDepthEnabled') || isCgDisabled(window.currentCgId)) {
      window.currentChara.filters = [];
      if (window.jiggledBaseMapMesh) {
        window.jiggledBaseMapMesh.visible = false;
      }
      return;
    }
    if (window.currentDepthUrl && window.currentDepthUrl.includes('http')) {
      if (
        window.displacementSprite &&
        window.displacementSprite.texture &&
        window.currentLoadedCgId === window.currentCgId &&
        window.displacementSprite.width != 1
      ) {
        window.currentChara.filters = [window.displacementFilter];
        if (window.jiggledBaseMapMesh) {
          window.jiggledBaseMapMesh.visible = true;
        }
      } else {
        loadDepthUrl(window.currentDepthUrl, window.currentChara, window.currentCgId);
      }
    }
  }

  function onPortChara(chara) {
    const cfg = getConfig();
    window.portOffset = -window.charal + window.charah.x;
    window.portOffsetR = window.charar;

    const url1 = window.displacementPath?.replace(
      SHIP_CG_REGEX,
      'https://kantai3d.com/dp2/$1_$2_v$4.png'
    );
    const cgId = extractCgId(window.displacementPath);
    if (cgId) window.currentCgId = cgId;
    window.currentChara = chara;
    window.currentDepthUrl = url1;
    window.currentLoadedCgId = null;

    if (cfg.enableFpsToggle) {
      createjs.Ticker.setFPS(getPref('is120Enabled') ? 120 : 60);
    }
    window.displacementFilter = PIXI.DepthPerspectiveFilter;

    if (getPref('isDepthEnabled') && !isCgDisabled(cgId) && url1?.includes('http')) {
      loadDepthUrl(url1, chara, cgId);
    } else {
      chara.filters = [];
    }
  }

  function prepareJiggle(baseMap, depthMap) {
    window.jigglePositions = [];
    window.jiggleVelocities = [];
    window.jiggleForces = [];
    window.jiggleStaticFlags = [];
    window.jiggleMovement = [];
    window.damping = [];
    window.springiness = [];
    window.jiggleWeights = [];
    window.jiggleRestPositions = [];
    window.jiggleActive = false;

    const depthImg = depthMap.baseTexture.source;
    const tempCanvas = document.createElement('canvas');
    tempCanvas.width = depthImg.width;
    tempCanvas.height = depthImg.height;
    const tmCtx = tempCanvas.getContext('2d');
    tmCtx.drawImage(depthImg, 0, 0);
    const tmImageData = tmCtx.getImageData(0, 0, depthImg.width, depthImg.height);
    const dmData = tmImageData.data;

    window.jiggleMeshW = Math.ceil(baseMap.width / 10.0);
    window.jiggleMeshH = Math.ceil(baseMap.height / 10.0);
    window.gridW = baseMap.width / (window.jiggleMeshW - 1.0);
    window.gridH = baseMap.height / (window.jiggleMeshH - 1.0);

    // Read original B-channel jiggle weights BEFORE overwriting B with the
    // empty-space skip map below.
    window.hasJiggle = false;
    for (let y = 0; y < window.jiggleMeshH; y++) {
      for (let x = 0; x < window.jiggleMeshW; x++) {
        window.jigglePositions.push({ x: window.gridW * x, y: y * window.gridH });
        window.jiggleVelocities.push({ x: 0, y: 0 });
        window.jiggleForces.push({ x: 0, y: 0 });

        const sx = Math.min(Math.floor(x * window.gridW), depthImg.width - 1);
        const sy = Math.min(Math.floor(y * window.gridH), depthImg.height - 1);
        const pixelIdx = (sy * depthImg.width + sx) * 4;
        const r = dmData[pixelIdx + 0];
        const b = dmData[pixelIdx + 2];
        if (b > 0) window.hasJiggle = true;

        const w = b / 255.0;
        window.jiggleWeights.push(w);
        window.jiggleRestPositions.push({ x: window.gridW * x, y: y * window.gridH });
        window.damping.push(0.08 + (1.0 - w) * 0.14);
        window.springiness.push(0.18 + (1.0 - w) * 0.25);

        window.jiggleStaticFlags.push(b == 0);
        window.jiggleMovement.push(w * (0.85 + 0.3 * Math.abs((r - 127.0) / 128.0)));
      }
    }

    let maskedDepthTex = null;
    window.depthRange = [0.0, 1.0];
    window.depthSkipRadius = 0.0;
    try {
      if (baseMap && baseMap.baseTexture && baseMap.baseTexture.source) {
        const bmCanvas = document.createElement('canvas');
        bmCanvas.width = depthImg.width;
        bmCanvas.height = depthImg.height;
        const bmCtx = bmCanvas.getContext('2d');
        const fr = baseMap.frame;
        if (fr && fr.width > 0 && fr.height > 0) {
          bmCtx.drawImage(
            baseMap.baseTexture.source,
            fr.x, fr.y, fr.width, fr.height,
            0, 0, depthImg.width, depthImg.height
          );
        } else {
          bmCtx.drawImage(baseMap.baseTexture.source, 0, 0, depthImg.width, depthImg.height);
        }
        const bmData = bmCtx.getImageData(0, 0, depthImg.width, depthImg.height).data;
        const dw = depthImg.width;
        const dh = depthImg.height;
        const Rb = 6;
        const gw = (dw + 3) >> 2;
        const gh = (dh + 3) >> 2;
        const grid = new Uint8Array(gw * gh);
        let minD = 255;
        let maxD = 0;

        for (let y = 0; y < dh; y++) {
          const gy = (y >> 2) * gw;
          const rowOff = y * dw;
          for (let x = 0; x < dw; x++) {
            const i = (rowOff + x) * 4;
            if (bmData[i + 3] <= 1) {
              dmData[i] = 0;
              dmData[i + 1] = 0;
              continue;
            }
            const r = dmData[i];
            const g = dmData[i + 1];
            const v = (r === 0 && g === 0) ? 0 : Math.min(255, r + (g > 0 ? 1 : 0));
            if (v > 0) {
              if (r < minD) minD = r;
              if (v > maxD) maxD = v;
            }
            const gi = gy + (x >> 2);
            if (v > grid[gi]) grid[gi] = v;
          }
        }

        const gRow = new Uint8Array(gw * gh);
        const gMax = new Uint8Array(gw * gh);
        const qIdx = new Int32Array(Math.max(gw, gh));
        const qVal = new Uint8Array(Math.max(gw, gh));
        for (let y = 0; y < gh; y++) {
          const base = y * gw;
          let hd = 0, tl = 0;
          for (let x = 0; x < gw + Rb; x++) {
            if (x < gw) {
              const v = grid[base + x];
              while (tl > hd && qVal[tl - 1] <= v) tl--;
              qIdx[tl] = x;
              qVal[tl] = v;
              tl++;
            }
            const ox = x - Rb;
            if (ox >= 0) {
              while (hd < tl && qIdx[hd] < ox - Rb) hd++;
              gRow[base + ox] = qVal[hd];
            }
          }
        }
        for (let x = 0; x < gw; x++) {
          let hd = 0, tl = 0;
          for (let y = 0; y < gh + Rb; y++) {
            if (y < gh) {
              const v = gRow[y * gw + x];
              while (tl > hd && qVal[tl - 1] <= v) tl--;
              qIdx[tl] = y;
              qVal[tl] = v;
              tl++;
            }
            const oy = y - Rb;
            if (oy >= 0) {
              while (hd < tl && qIdx[hd] < oy - Rb) hd++;
              gMax[oy * gw + x] = qVal[hd];
            }
          }
        }
        for (let y = 0; y < dh; y++) {
          const gy = (y >> 2) * gw;
          const rowOff = y * dw;
          for (let x = 0; x < dw; x++) {
            dmData[(rowOff + x) * 4 + 2] = gMax[gy + (x >> 2)];
          }
        }

        tmCtx.putImageData(tmImageData, 0, 0);
        if (window.maskedDepthTex) {
          try { window.maskedDepthTex.destroy(true); } catch (e) {}
        }
        maskedDepthTex = PIXI.Texture.fromCanvas(tempCanvas, PIXI.SCALE_MODES.NEAREST);
        if (maskedDepthTex && maskedDepthTex.baseTexture) {
          maskedDepthTex.baseTexture.scaleMode = PIXI.SCALE_MODES.NEAREST;
        }
        window.maskedDepthTex = maskedDepthTex;
        window.depthRange = maxD === 0 ? [0.0, 1.0] : [minD / 255.0, maxD / 255.0];
        window.depthSkipRadius = window.hasJiggle ? 12.0 : (Rb * 4 - 4);
      }
    } catch (e) { /* ignore cross-origin source */ }

    if (window.hasJiggle) {
      // Jiggled depth map mesh & render texture
      window.jiggledDepthMapMesh = new PIXI.mesh.Plane(
        maskedDepthTex || window.displacementSprite.texture,
        window.jiggleMeshW,
        window.jiggleMeshH
      );
      window.jiggledDepthMapMesh.visible = false;

      window.jiggledDepthMapRT = new PIXI.Sprite(
        PIXI.RenderTexture.create(baseMap.width, baseMap.height, PIXI.SCALE_MODES.NEAREST)
      );
      if (window.jiggledDepthMapRT.texture && window.jiggledDepthMapRT.texture.baseTexture) {
        window.jiggledDepthMapRT.texture.baseTexture.scaleMode = PIXI.SCALE_MODES.NEAREST;
      }
      window.jiggledDepthMapRT.visible = false;

      window.jiggledBaseMapMesh = new PIXI.mesh.Plane(
        baseMap,
        window.jiggleMeshW,
        window.jiggleMeshH
      );

      window.pixiApp.stage.addChild(window.jiggledDepthMapMesh);
      window.pixiApp.stage.addChild(window.jiggledDepthMapRT);
      window.currentChara.addChild(window.jiggledBaseMapMesh);
    } else {
      window.jiggledDepthMapMesh = null;
      window.jiggledDepthMapRT = null;
      window.jiggledBaseMapMesh = null;
    }

    window.Mx = null;
    window.My = null;
    window.Mx2 = null;
    window.My2 = null;
  }

  const MAX_TILT_OFFSET = 0.5;
  let jiggleDragging = false;
  let jiggleGrabX = 0;
  let jiggleGrabY = 0;
  let jiggleCurX = 0;
  let jiggleCurY = 0;
  let prevPokeX = null;
  let prevPokeY = null;

  function resetParallaxTracking() {
    window.mousex1 = null;
    window.mousey1 = null;
    window.Mx = null;
    window.My = null;
    window.Mx2 = null;
    window.My2 = null;
    prevPokeX = null;
    prevPokeY = null;
    jiggleDragging = false;
  }

  function screenToCharaLocal(gx, gy) {
    if (!window.currentChara || !window.currentChara.worldTransform) return null;
    const wt = window.currentChara.worldTransform;
    const det = wt.a * wt.d - wt.b * wt.c;
    if (Math.abs(det) <= 1e-6) return null;
    return [
      ((gx - wt.tx) * wt.d - (gy - wt.ty) * wt.c) / det,
      ((gy - wt.ty) * wt.a - (gx - wt.tx) * wt.b) / det
    ];
  }

  function clientToPixiGlobal(clientX, clientY) {
    if (!window.pixiApp || !window.pixiApp.view || !window.pixiApp.renderer) return null;
    const rect = window.pixiApp.view.getBoundingClientRect();
    if (!rect.width || !rect.height) return null;
    const res = window.pixiApp.renderer.resolution || 1;
    const gx = ((clientX - rect.left) / rect.width) * (window.pixiApp.renderer.width / res);
    const gy = ((clientY - rect.top) / rect.height) * (window.pixiApp.renderer.height / res);
    return [gx, gy];
  }

  function applyCursorPokeImpulse(cx, cy, vx, vy, radius) {
    if (!window.hasJiggle || !window.jigglePositions || !window.jiggleWeights) return;
    const r2 = radius * radius;
    const sigma2 = 2.0 * (radius * 0.45) * (radius * 0.45);
    for (let i = 0; i < window.jigglePositions.length; i++) {
      if (window.jiggleStaticFlags[i]) continue;
      const w = window.jiggleWeights[i] || 0;
      if (w <= 0) continue;
      const p = window.jigglePositions[i];
      const dx = p.x - cx;
      const dy = p.y - cy;
      const d2 = dx * dx + dy * dy;
      if (d2 < r2) {
        const falloff = Math.exp(-d2 / sigma2) * w;
        window.jiggleVelocities[i].x += vx * falloff * 0.75;
        window.jiggleVelocities[i].y += vy * falloff * 0.75;
        window.jiggleActive = true;
      }
    }
  }

  function bindParallaxListeners() {
    if (window.__k3dInputListenersBound) return;
    window.__k3dInputListenersBound = true;
    window.addEventListener('blur', resetParallaxTracking);
    window.addEventListener('pointerdown', function (e) {
      if (e.button !== undefined && e.button !== 0) return;
      if (!window.hasJiggle || !window.currentChara || !window.currentChara.texture) return;
      const g = clientToPixiGlobal(e.clientX, e.clientY);
      if (!g) return;
      const loc = screenToCharaLocal(g[0], g[1]);
      if (!loc) return;
      const tex = window.currentChara.texture;
      if (loc[0] >= 0 && loc[0] <= tex.width && loc[1] >= 0 && loc[1] <= tex.height) {
        jiggleDragging = true;
        jiggleGrabX = jiggleCurX = loc[0];
        jiggleGrabY = jiggleCurY = loc[1];
        window.jiggleActive = true;
        applyCursorPokeImpulse(loc[0], loc[1], 0, 9.0, 65.0);
      }
    }, { passive: true });
    window.addEventListener('pointermove', function (e) {
      if (!jiggleDragging) return;
      const g = clientToPixiGlobal(e.clientX, e.clientY);
      if (!g) return;
      const loc = screenToCharaLocal(g[0], g[1]);
      if (!loc) return;
      jiggleCurX = loc[0];
      jiggleCurY = loc[1];
    }, { passive: true });
    window.addEventListener('pointerup', function () {
      jiggleDragging = false;
    }, { passive: true });
    window.addEventListener('pointercancel', function () {
      jiggleDragging = false;
    }, { passive: true });
    if (typeof document !== 'undefined') {
      document.addEventListener('visibilitychange', function () {
        if (document.hidden) resetParallaxTracking();
      });
      document.addEventListener('mouseleave', function () {
        window.mouseoutside = true;
        resetParallaxTracking();
      });
      document.addEventListener('mouseenter', function () {
        window.mouseoutside = false;
        resetParallaxTracking();
      });
    }
  }
  bindParallaxListeners();

  function clampTiltTarget(x, y) {
    const len = Math.hypot(x, y);
    if (len > MAX_TILT_OFFSET) {
      const s = MAX_TILT_OFFSET / len;
      return [x * s, y * s];
    }
    return [x, y];
  }

  function applySmoothedOffset(targetX, targetY, rawDt) {
    if (
      !window.displacementFilter ||
      !window.displacementFilter.uniforms ||
      !window.displacementFilter.uniforms.offset
    ) {
      return;
    }

    const [tx, ty] = clampTiltTarget(targetX, targetY);
    const prev = window.displacementFilter.uniforms.offset;
    const curX = Number.isFinite(prev[0]) ? prev[0] : 0.0;
    const curY = Number.isFinite(prev[1]) ? prev[1] : 0.0;

    const dtClamped = Math.min(Math.max(rawDt || 16, 1), 50);
    const alpha = 1.0 - Math.exp(-dtClamped / 65.0);
    let stepX = (tx - curX) * alpha;
    let stepY = (ty - curY) * alpha;
    const stepLen = Math.hypot(stepX, stepY);
    const maxStep = 1.8 * (dtClamped / 1000.0);
    if (stepLen > maxStep && stepLen > 1e-6) {
      const s = maxStep / stepLen;
      stepX *= s;
      stepY *= s;
    }

    window.displacementFilter.uniforms.offset = clampTiltTarget(curX + stepX, curY + stepY);
  }

  const GYRO_OFFSET_SCALE = 0.35;

  function refreshGyroData() {
    const now = Date.now();
    const rawDt = window.gyrot ? now - window.gyrot : 16;
    window.gyrot = now;
    if (rawDt > 100) {
      window.Mx = null;
      window.My = null;
      window.Mx2 = null;
      window.My2 = null;
    }

    if (
      !window.displacementFilter ||
      !window.displacementFilter.uniforms
    ) {
      return;
    }

    const tx = (Number(window.kantai3dInterface.getX()) || 0) * GYRO_OFFSET_SCALE;
    const ty = (Number(window.kantai3dInterface.getY()) || 0) * GYRO_OFFSET_SCALE;
    window.displacementFilter.uniforms.offset = clampTiltTarget(tx, ty);
  }

  function updateMouseParallax() {
    const now = Date.now();
    const rawDt = window.mouset ? now - window.mouset : 16;
    const mousex2 = window.pixiApp.renderer.plugins.interaction.mouse.global.x;
    const mousey2 = window.pixiApp.renderer.plugins.interaction.mouse.global.y;

    if (window.mousex == null) window.mousex = 0;
    if (window.mousey == null) window.mousey = 0;

    if (rawDt > 100) {
      window.mousex1 = mousex2;
      window.mousey1 = mousey2;
      window.Mx = null;
      window.My = null;
      window.Mx2 = null;
      window.My2 = null;
      prevPokeX = null;
      prevPokeY = null;
      if (rawDt > 500) {
        window.mousex = 0;
        window.mousey = 0;
      }
    } else if (!window.mouseoutside) {
      if (window.mousex1 == null || window.mousey1 == null) {
        window.mousex1 = mousex2;
        window.mousey1 = mousey2;
      } else {
        let dx = mousex2 - window.mousex1;
        let dy = mousey2 - window.mousey1;
        if (Math.hypot(dx, dy) > 250) {
          dx = 0;
          dy = 0;
        } else {
          dx = Math.max(-80, Math.min(80, dx));
          dy = Math.max(-80, Math.min(80, dy));
        }
        window.mousex = Math.max(-6000, Math.min(6000, window.mousex + dx * 16.67));
        window.mousey = Math.max(-6000, Math.min(6000, window.mousey + dy * 16.67));
        window.mousex1 = mousex2;
        window.mousey1 = mousey2;
      }

      if (window.hasJiggle && !jiggleDragging) {
        const loc = screenToCharaLocal(mousex2, mousey2);
        if (loc) {
          if (prevPokeX !== null && prevPokeY !== null) {
            let vx = loc[0] - prevPokeX;
            let vy = loc[1] - prevPokeY;
            const speed = Math.hypot(vx, vy);
            if (speed > 0.5 && speed <= 200.0) {
              vx = Math.max(-35.0, Math.min(35.0, vx));
              vy = Math.max(-35.0, Math.min(35.0, vy));
              applyCursorPokeImpulse(loc[0], loc[1], vx, vy, 60.0);
            }
          }
          prevPokeX = loc[0];
          prevPokeY = loc[1];
        } else {
          prevPokeX = null;
          prevPokeY = null;
        }
      } else {
        prevPokeX = null;
        prevPokeY = null;
      }
    } else {
      prevPokeX = null;
      prevPokeY = null;
    }

    const flip =
      (window.currentChara.transform.position.x - window.portOffset) / window.portOffsetR - 0.5;
    const targetX = flip * ((window.mousex / 1200.0) * 0.05) * 1.3;
    const targetY = 0.02 * (window.charasin || 0) - 0.01 + ((window.mousey / 720.0) * 0.05) * 0.6;
    applySmoothedOffset(targetX, targetY, rawDt);

    const decay = Math.pow(0.9, Math.min(Math.max(rawDt, 0), 500) / 30.0);
    window.mousex *= decay;
    window.mousey *= decay;
    window.mouset = now;
  }

  function resetForce(x, y) {
    window.jiggleForces[y * window.jiggleMeshW + x] = { x: 0, y: 0 };
  }

  function addForce(x, y, addX, addY) {
    const f = window.jiggleForces[y * window.jiggleMeshW + x];
    f.x += addX;
    f.y += addY;
  }

  function addDampingForce(x, y) {
    const idx = y * window.jiggleMeshW + x;
    const v = window.jiggleVelocities[idx];
    const f = window.jiggleForces[idx];
    f.x -= v.x * window.damping[idx];
    f.y -= v.y * window.damping[idx];
  }

  function update(x, y) {
    const idx = y * window.jiggleMeshW + x;
    const p = window.jigglePositions[idx];
    const v = window.jiggleVelocities[idx];
    const f = window.jiggleForces[idx];

    if (window.jiggleStaticFlags[idx] == false) {
      v.x += f.x;
      v.y += f.y;
      p.x += v.x;
      p.y += v.y;
    }
  }

  function springUpdate(x1, y1, x2, y2) {
    const idx1 = y1 * window.jiggleMeshW + x1;
    const idx2 = y2 * window.jiggleMeshW + x2;
    if (window.jiggleStaticFlags[idx1] && window.jiggleStaticFlags[idx2]) {
      return;
    }

    const distanceOrigin = (x2 - x1) * window.gridW + (y2 - y1) * window.gridH;
    const p1 = window.jigglePositions[idx1];
    const p2 = window.jigglePositions[idx2];
    const dx = p1.x - p2.x;
    const dy = p1.y - p2.y;
    const distance = Math.sqrt(dx * dx + dy * dy);
    if (distance <= 1e-6) {
      return;
    }

    const springiness = (window.springiness[idx1] + window.springiness[idx2]) * 0.5;
    const springForce = (springiness * (distanceOrigin - distance)) / distance;
    const fx = dx * springForce;
    const fy = dy * springForce;

    addForce(x1, y1, fx, fy);
    addForce(x2, y2, -fx, -fy);
  }

  PIXI.DepthPerspectiveFilter = new PIXI.Filter(null, `precision mediump float;
#ifdef GL_FRAGMENT_PRECISION_HIGH
precision highp float;
#endif
const float compression = 1.0;
const float dmin = 0.0;
const float dmax = 1.0;

uniform vec2 offset;

uniform sampler2D uSampler;
uniform sampler2D displacementMap;

uniform float textureScale;

uniform vec2 textureSize;
uniform vec2 frameSize;
uniform vec2 filterAreaOffset;

uniform float padding;
uniform vec4 filterArea;
uniform vec4 filterClamp;

varying vec2 vTextureCoord;
varying vec4 vColor;
uniform vec2 mapDimensions;
uniform float scale;
uniform float focus;
uniform float skipRadius;
uniform vec2 depthRange;

// Depth is stored as 16 bits split across R (high byte) and G (low byte):
// v16 = R*256 + G, normalised back to 0..1.
float sampleDepthUv(vec2 c)
{
    if (c.x <= 0.0 || c.x >= 1.0 || c.y <= 0.0 || c.y >= 1.0)
    {
        return dmin;
    }
    vec4 d = texture2D(displacementMap, c);
    return clamp((d.r * 256.0 + d.g) / 257.0, dmin, dmax);
}

// Returns vec2(exactDepth16, conservativeBlockMax) in a single texture read.
vec2 sampleDepthAndMaxUv(vec2 c)
{
    if (c.x <= 0.0 || c.x >= 1.0 || c.y <= 0.0 || c.y >= 1.0)
    {
        return vec2(dmin, dmax);
    }
    vec4 d = texture2D(displacementMap, c);
    return vec2(clamp((d.r * 256.0 + d.g) / 257.0, dmin, dmax), d.b);
}

vec2 evalRayUv(vec2 pStart, vec2 pDelta, float wStart, float wDelta, float t)
{
    return (pStart - t * pDelta) / (wStart - t * wDelta) + 0.5;
}

void clipHalfSpace(float a, float b, inout float tEnter, inout float tExit)
{
    if (b > 1e-6)
    {
        tExit = min(tExit, a / b);
    }
    else if (b < -1e-6)
    {
        tEnter = max(tEnter, a / b);
    }
    else if (a < 0.0)
    {
        tEnter = 2.0;
    }
}

vec2 uvToSamplerCoord(vec2 uv)
{
    return (uv * (textureSize * textureScale) + filterAreaOffset + padding) / max(frameSize, vec2(1.0));
}

float refineCliffDepthUv(vec2 pStart, vec2 pDelta, float wStart, float wDelta, float t0, float t1)
{
    float d0 = 1.0 - t0 * compression;
    float d1 = 1.0 - t1 * compression;
    for (int j = 0; j < 5; ++j)
    {
        float tm = 0.5 * (t0 + t1);
        float dm = 0.5 * (d0 + d1);
        if (dm > sampleDepthUv(evalRayUv(pStart, pDelta, wStart, wDelta, tm)))
        {
            t0 = tm;
            d0 = dm;
        }
        else
        {
            t1 = tm;
            d1 = dm;
        }
    }
    return 0.5 * (d0 + d1);
}

#define MAXITERS 256

void main(void)
{
    float offLen = length(offset);
    if (offLen < 0.0005)
    {
        gl_FragColor = texture2D(uSampler, vTextureCoord);
        return;
    }

    vec2 invTexScale = 1.0 / max(textureSize * textureScale, vec2(1.0));
    vec2 posUv = (vTextureCoord * frameSize - filterAreaOffset - padding) * invTexScale;

    vec2 imgScale = textureSize / max(textureSize.x, textureSize.y);
    vec2 pScreen = (posUv - 0.5) * imgScale;
    float yaw = offset.x * 1.15;
    float pitch = offset.y * 1.15;
    float zScale = 3.0 * scale;
    float zFront = (1.0 - focus) * zScale;
    float zBack  = -focus * zScale;
    float perspK = min(0.45, 0.55 / max(zFront, 0.01));

    float cy = cos(yaw), sy = sin(yaw);
    float cx = cos(pitch), sx = sin(pitch);
    vec3 right   = vec3(cy, 0.0, -sy);
    vec3 down    = vec3(sy * sx, cx, cy * sx);
    vec3 forward = vec3(-sy * cx, sx, -cy * cx);

    vec3 rayO = pScreen.x * right + pScreen.y * down;
    vec3 rayD = (perspK * pScreen.x) * right + (perspK * pScreen.y) * down + forward;
    float dz = min(rayD.z, -0.05);

    float lamFront = (zFront - rayO.z) / dz;
    float lamBack  = (zBack - rayO.z) / dz;

    vec2 pStart = (rayO.xy + lamFront * rayD.xy) / imgScale;
    vec2 pEnd = (rayO.xy + lamBack * rayD.xy) / imgScale;
    vec2 pDelta = pStart - pEnd;
    float wStart = 1.0 - perspK * zFront;
    float wEnd = 1.0 - perspK * zBack;
    float wDelta = wStart - wEnd;

    float tEnter = 0.0;
    float tExit = 1.0;
    vec2 aMin = pStart + 0.5 * wStart;
    vec2 bMin = pDelta + 0.5 * wDelta;
    vec2 aMax = 0.5 * wStart - pStart;
    vec2 bMax = 0.5 * wDelta - pDelta;
    clipHalfSpace(aMin.x, bMin.x, tEnter, tExit);
    clipHalfSpace(aMin.y, bMin.y, tEnter, tExit);
    clipHalfSpace(aMax.x, bMax.x, tEnter, tExit);
    clipHalfSpace(aMax.y, bMax.y, tEnter, tExit);

    float wMin = max(min(wStart, wStart - wDelta), 0.1);
    vec2 uvDerivNum = pDelta * wStart - pStart * wDelta;
    vec2 rayTex = (uvDerivNum / (wMin * wMin)) * textureSize;
    float rayTexLen = length(rayTex);
    float targetTexStep = max(1.5, 0.9 / max(textureScale, 0.25));
    float fineSteps = min(skipRadius > 0.5 ? 400.0 : float(MAXITERS), max(rayTexLen / targetTexStep, 24.0));
    float dstep = compression / max(fineSteps - 1.0, 1.0);

    float dRangeMin = depthRange.y > 0.001 ? depthRange.x : 0.0;
    float dRangeMax = depthRange.y > 0.001 ? depthRange.y : 1.0;
    tEnter = max(tEnter, max(0.0, 1.0 - dRangeMax - 0.005));
    tExit = min(tExit, min(1.0, 1.0 - dRangeMin + dstep * 2.0 + 0.01));

    if (tEnter > tExit)
    {
        gl_FragColor = vec4(0.0);
        return;
    }

    float spanT = max(tExit - tEnter, 0.0001);
    dstep = max(dstep, spanT / float(MAXITERS - 3));
    float tstep = dstep;
    float texelStep = rayTexLen * tstep;
    float tiltFactor = smoothstep(0.015, 0.22, offLen);
    vec2 invTexSize = 1.0 / max(textureSize, vec2(1.0));
    vec2 backDirUv = (rayTexLen > 0.0001 ? (rayTex / rayTexLen) : vec2(0.0, 1.0)) * invTexSize;

    float t = tEnter;
    float maxAxisTex = max(abs(rayTex.x), abs(rayTex.y));
    float maxJumpT = (skipRadius > 0.5 && maxAxisTex > 0.5) ? (skipRadius / maxAxisTex) : 0.0;

    float tLast = t;
    float tPrev = t;
    float tHit = t;

    float weigth = 1.0;
    float dpos = 1.0 - t * compression;
    float dposLast = dpos;
    float depthLast = dmin;
    float depthPrev = dmin;
    float depthHit = dmin;
    bool hit = false;
    bool wasAbove = true;
    bool justSkipped = false;
    float cliffThickness = dstep * 1.5;

    int cliffCount = 0;
    float cliffT0 = 0.0;
    float cliffAlpha0 = 0.0;
    float cliffT1 = 0.0;
    float cliffAlpha1 = 0.0;

    // Zero continue statements in the loop to avoid ANGLE/D3D11 fxc miscompilation.
    for (int i = 0; i < MAXITERS; ++i)
    {
        if (t > tExit + 0.0001) break;
        bool atEnd = (t >= tExit - 0.0001);
        vec2 vposUv = evalRayUv(pStart, pDelta, wStart, wDelta, t);
        dpos = 1.0 - t * compression;
        vec2 dm = sampleDepthAndMaxUv(vposUv);
        float depth = dm.x;

        float dtSkip = min(maxJumpT, dpos - (dm.y + 0.005));
        if (wasAbove && maxJumpT > tstep && dtSkip > tstep * 1.5)
        {
            tPrev = t;
            depthPrev = depth;
            tLast = t;
            depthLast = depth;
            dposLast = dpos;
            justSkipped = true;
            t += dtSkip;
        }
        else if (dpos > depth)
        {
            if (!wasAbove || justSkipped)
            {
                tPrev = t;
                depthPrev = depth;
            }
            else
            {
                tPrev = tLast;
                depthPrev = depthLast;
            }
            wasAbove = true;
            justSkipped = false;
            tLast = t;
            depthLast = depth;
            dposLast = dpos;
            t += tstep;
        }
        else if (wasAbove)
        {
            bool passed = false;

            if (depthLast <= 0.001 && (depth - dpos) > cliffThickness)
            {
                wasAbove = false;
                passed = true;
            }

            if (!passed && depthLast > 0.001 && cliffCount < 2 && tiltFactor > 0.001)
            {
                bool midCliffStep = (depthPrev > 0.001) && ((depthLast - depthPrev) > 0.025) && ((depth - depthLast) > 0.015);
                float floorDepth = midCliffStep ? depthPrev : depthLast;
                float cliffT = midCliffStep ? tPrev : tLast;

                if ((depth - floorDepth) > 0.015)
                {
                    float aheadDepth = max(depth, sampleDepthUv(vposUv - backDirUv * 2.5));
                    float cliffJump = aheadDepth - floorDepth;
                    vec2 vposFloor = evalRayUv(pStart, pDelta, wStart, wDelta, cliffT);
                    float localSpan = length((vposUv - vposFloor) * textureSize) + 2.5;
                    float cliffSlope = cliffJump / max(localSpan, 1.0);
                    float cliffSeverity = tiltFactor * smoothstep(0.045, 0.095, cliffJump) * smoothstep(0.004, 0.015, cliffSlope);
                    float dCross = refineCliffDepthUv(pStart, pDelta, wStart, wDelta, tLast, t);
                    bool hitWall = (dCross < depth - 0.003) || ((aheadDepth - depth) > 0.045 && (aheadDepth - dCross) > 0.045);
                    if (hitWall)
                    {
                        float aboveBottom = max(dCross - floorDepth, 0.0);
                        float fadeSpan = clamp(cliffJump * 0.75, 0.035, 0.16);
                        float tFade = clamp(aboveBottom / fadeSpan, 0.0, 1.0);
                        float oneMinusT = 1.0 - tFade;
                        float cliffFade = oneMinusT * oneMinusT * oneMinusT;
                        float layerAlpha = mix(1.0, cliffFade, cliffSeverity);

                        if (layerAlpha < 0.99)
                        {
                            if (layerAlpha > 0.005)
                            {
                                if (cliffCount == 0)
                                {
                                    cliffT0 = cliffT;
                                    cliffAlpha0 = layerAlpha;
                                }
                                else
                                {
                                    cliffT1 = cliffT;
                                    cliffAlpha1 = layerAlpha;
                                }
                                cliffCount++;
                            }
                            wasAbove = false;
                            passed = true;
                        }
                    }
                }
            }

            if (!passed)
            {
                tHit = t;
                depthHit = depth;
                weigth = (depth - dposLast) / dstep;
                hit = true;
                break;
            }
            t += tstep * 2.0;
        }
        else
        {
            t += tstep * 2.0;
        }
        if (!atEnd && t > tExit) t = tExit;
    }

    vec4 accum = vec4(0.0);
    float transmittance = 1.0;

    if (cliffCount >= 1)
    {
        vec4 c0 = texture2D(uSampler, uvToSamplerCoord(evalRayUv(pStart, pDelta, wStart, wDelta, cliffT0)));
        accum += transmittance * c0 * cliffAlpha0;
        transmittance *= (1.0 - c0.a * cliffAlpha0);
    }

    if (cliffCount >= 2 && transmittance > 0.01)
    {
        vec4 c1 = texture2D(uSampler, uvToSamplerCoord(evalRayUv(pStart, pDelta, wStart, wDelta, cliffT1)));
        accum += transmittance * c1 * cliffAlpha1;
        transmittance *= (1.0 - c1.a * cliffAlpha1);
    }

    if (hit && transmittance > 0.001)
    {
        float overshoot = clamp(weigth * 0.5 + 0.5, 0.0, 3.0);
        float tCoord = tHit - overshoot * (tHit - tLast);
        vec4 col = texture2D(uSampler, uvToSamplerCoord(evalRayUv(pStart, pDelta, wStart, wDelta, tCoord)));
        if (!(depthHit <= 0.001 && col.a < 0.5))
        {
            accum += transmittance * col;
        }
    }

    gl_FragColor = accum;
}`);

  PIXI.DepthPerspectiveFilter.apply = function (filterManager, input, output) {
    if (typeof window.kantai3dInterface !== 'undefined') {
      refreshGyroData();
    }

    this.uniforms.padding = this.padding;

    this.uniforms.frameSize = {
      0: input.size.width,
      1: input.size.height
    };

    this.uniforms.filterAreaOffset = {
      0: Math.min(window.currentChara.worldTransform.tx, 0.0),
      1: Math.min(window.currentChara.worldTransform.ty, 0.0)
    };

    this.uniforms.depthRange = window.depthRange || [0.0, 1.0];
    this.uniforms.skipRadius = window.depthSkipRadius || 0.0;

    if (typeof window.kantai3dInterface === 'undefined') {
      updateMouseParallax();
    }

    if (
      window.hasJiggle &&
      window.jiggledBaseMapMesh &&
      window.jiggledDepthMapMesh &&
      window.jiggledDepthMapRT
    ) {
      const vertices = window.jiggledBaseMapMesh.vertices;
      const vertices2 = window.jiggledDepthMapMesh.vertices;

      const newMx = window.displacementFilter.uniforms.offset[0];
      const newMy = window.displacementFilter.uniforms.offset[1];

      const baseMap = window.currentChara.texture;
      const depthMap = window.displacementSprite.texture;
      if (baseMap && baseMap.baseTexture && depthMap && depthMap.baseTexture) {
        window.My2 = window.My;
        window.Mx2 = window.Mx;
        window.My = newMy;
        window.Mx = newMx;

        let aX = 0;
        let aY = 0;
        if (
          window.Mx &&
          window.My &&
          window.Mx2 &&
          window.My2 &&
          newMx != -999999 &&
          window.Mx != -999999 &&
          window.Mx2 != -999999
        ) {
          aX = Math.max(-0.12, Math.min(0.12, (window.Mx2 - window.Mx) - (window.Mx - newMx)));
          aY = Math.max(-0.12, Math.min(0.12, (window.My2 - window.My) - (window.My - newMy)));
          if (Math.abs(aX) + Math.abs(aY) > 0.0005) {
            window.jiggleActive = true;
          }
        }

        if (window.jiggleActive || jiggleDragging) {
          for (let y = 0; y < window.jiggleMeshH; y++) {
            for (let x = 0; x < window.jiggleMeshW; x++) {
              resetForce(x, y);
            }
          }

          if (Math.abs(aX) + Math.abs(aY) > 0) {
            for (let y = 0; y < window.jiggleMeshH; y++) {
              for (let x = 0; x < window.jiggleMeshW; x++) {
                const idx = y * window.jiggleMeshW + x;
                const m = window.jiggleMovement[idx];
                window.jiggleForces[idx].x += aX * m * -120;
                window.jiggleForces[idx].y += aY * m * 120;
              }
            }
          }

          for (let i = 0; i < window.jigglePositions.length; i++) {
            if (window.jiggleStaticFlags[i]) continue;
            const rest = window.jiggleRestPositions && window.jiggleRestPositions[i];
            if (!rest) continue;
            const p = window.jigglePositions[i];
            const f = window.jiggleForces[i];
            const w = window.jiggleWeights[i] || 0;
            const kAnchor = 0.045 + (1.0 - w) * 0.08;
            f.x += (rest.x - p.x) * kAnchor;
            f.y += (rest.y - p.y) * kAnchor;
          }

          if (jiggleDragging) {
            let pullX = jiggleCurX - jiggleGrabX;
            let pullY = jiggleCurY - jiggleGrabY;
            const pullLen = Math.hypot(pullX, pullY);
            if (pullLen > 30.0 && pullLen > 1e-6) {
              const ps = 30.0 / pullLen;
              pullX *= ps;
              pullY *= ps;
            }
            const grabRadius2 = 85.0 * 85.0;
            const grabSigma2 = 2.0 * (85.0 * 0.45) * (85.0 * 0.45);
            for (let i = 0; i < window.jigglePositions.length; i++) {
              if (window.jiggleStaticFlags[i]) continue;
              const rest = window.jiggleRestPositions && window.jiggleRestPositions[i];
              if (!rest) continue;
              const dx = rest.x - jiggleGrabX;
              const dy = rest.y - jiggleGrabY;
              const d2 = dx * dx + dy * dy;
              if (d2 < grabRadius2) {
                const falloff = Math.exp(-d2 / grabSigma2) * (window.jiggleWeights[i] || 0);
                const pos = window.jigglePositions[i];
                const f = window.jiggleForces[i];
                f.x += (rest.x + pullX - pos.x) * 0.28 * falloff;
                f.y += (rest.y + pullY - pos.y) * 0.28 * falloff;
              }
            }
          }

          for (let y = 0; y < window.jiggleMeshH; y++) {
            for (let x = 0; x < window.jiggleMeshW; x++) {
              if (x != 0) {
                springUpdate(x - 1, y, x, y);
              }
              if (y != 0) {
                springUpdate(x, y - 1, x, y);
              }
            }
          }

          for (let y = 0; y < window.jiggleMeshH; y++) {
            for (let x = 0; x < window.jiggleMeshW; x++) {
              addDampingForce(x, y);
              update(x, y);
            }
          }

          let energy = 0;
          for (let i = 0; i < window.jigglePositions.length; i++) {
            const pos = window.jigglePositions[i];
            if (!window.jiggleStaticFlags[i] && window.jiggleRestPositions && window.jiggleRestPositions[i]) {
              const rest = window.jiggleRestPositions[i];
              const w = window.jiggleWeights[i] || 0;
              const maxDisp = 28.0 * w;
              const ox = pos.x - rest.x;
              const oy = pos.y - rest.y;
              const dLen = Math.hypot(ox, oy);
              if (dLen > maxDisp && dLen > 1e-6) {
                const s = maxDisp / dLen;
                pos.x = rest.x + ox * s;
                pos.y = rest.y + oy * s;
              }
              const vel = window.jiggleVelocities[i];
              energy += Math.abs(vel.x) + Math.abs(vel.y) + Math.abs(pos.x - rest.x) + Math.abs(pos.y - rest.y);
            }
            vertices[i * 2] = Math.min(Math.max(pos.x, 0), baseMap.width);
            vertices[i * 2 + 1] = Math.min(Math.max(pos.y, 0), baseMap.height);

            vertices2[i * 2] = vertices[i * 2];
            vertices2[i * 2 + 1] = vertices[i * 2 + 1];
          }

          if (!jiggleDragging && energy < 0.05) {
            for (let i = 0; i < window.jigglePositions.length; i++) {
              const rest = window.jiggleRestPositions && window.jiggleRestPositions[i];
              if (rest) {
                window.jigglePositions[i].x = rest.x;
                window.jigglePositions[i].y = rest.y;
                vertices[i * 2] = Math.min(Math.max(rest.x, 0), baseMap.width);
                vertices[i * 2 + 1] = Math.min(Math.max(rest.y, 0), baseMap.height);
                vertices2[i * 2] = vertices[i * 2];
                vertices2[i * 2 + 1] = vertices[i * 2 + 1];
              }
              window.jiggleVelocities[i].x = 0;
              window.jiggleVelocities[i].y = 0;
              window.jiggleForces[i].x = 0;
              window.jiggleForces[i].y = 0;
            }
            window.jiggleActive = false;
          }

          window.jiggledDepthMapMesh.visible = true;
          window.pixiApp.renderer.render(window.jiggledDepthMapMesh, window.jiggledDepthMapRT.texture);
          window.jiggledDepthMapMesh.visible = false;
          this.uniforms.displacementMap = window.jiggledDepthMapRT.texture;
        } else {
          this.uniforms.displacementMap = window.maskedDepthTex || window.displacementSprite.texture;
        }
      } else {
        this.uniforms.displacementMap = window.maskedDepthTex || window.displacementSprite.texture;
      }
    } else {
      this.uniforms.displacementMap = window.maskedDepthTex || window.displacementSprite.texture;
    }

    filterManager.applyFilter(this, input, output);
  };

  window.__k3d = {
    createOptionsUI,
    initOptionsUI,
    disposeOptionsUI,
    saveOptions,
    loadOptions,
    onPortChara
  };
})();
```
