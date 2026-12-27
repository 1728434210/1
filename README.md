<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f5f3ee">
  <title>世际轩 5-1401 · 互动户型</title>
  <link rel="icon" href="data:,">
  <link rel="stylesheet" href="./style.css">
</head>
<body>
  <main class="app-shell">
    <header class="topbar">
      <a class="brand" href="#" aria-label="回到户型">
        <span class="brand-mark">H</span>
        <span><strong>HOME / STUDIO</strong><small>空间规划工作台</small></span>
      </a>
      <div class="project-name">
        <span class="eyebrow">INTERACTIVE FLOOR PLAN</span>
        <h1>世际轩 <span>5-1401</span></h1>
      </div>
      <div class="top-actions">
        <span class="save-state"><i></i><span id="saveStatus">已自动保存</span></span>
        <button class="button button-quiet" id="resetView" title="恢复默认视角">重置视角</button>
        <button class="button button-primary" id="saveButton"><span class="save-icon">↧</span> 保存方案</button>
      </div>
    </header>

    <section class="workspace">
      <aside class="left-rail">
        <div class="rail-section">
          <div class="section-heading"><span>场景</span><span class="tiny-count">01</span></div>
          <button class="rail-item active" id="view3d"><span class="rail-icon">◩</span><span>3D 空间</span><kbd>1</kbd></button>
          <button class="rail-item" id="viewTop"><span class="rail-icon">▦</span><span>俯视平面</span><kbd>2</kbd></button>
          <button class="rail-item" id="toggleWalls"><span class="rail-icon">◫</span><span>隐藏墙体</span><span class="switch on"></span></button>
        </div>
        <div class="rail-section tools-section">
          <div class="section-heading"><span>添加家具</span><span class="tiny-count">DRAG</span></div>
          <button class="tool-item" data-furniture="sofa"><span class="tool-swatch swatch-sofa">▰</span><span><b>沙发</b><small>客厅 · 2.2 × 0.9m</small></span><span class="add-symbol">＋</span></button>
          <button class="tool-item" data-furniture="bed"><span class="tool-swatch swatch-bed">▱</span><span><b>双人床</b><small>卧室 · 1.8 × 2.0m</small></span><span class="add-symbol">＋</span></button>
          <button class="tool-item" data-furniture="wardrobe"><span class="tool-swatch swatch-wardrobe">▥</span><span><b>定制衣柜</b><small>全屋定制 · 2.4 × 0.6m</small></span><span class="add-symbol">＋</span></button>
          <button class="tool-item" data-furniture="table"><span class="tool-swatch swatch-table">▤</span><span><b>餐桌</b><small>餐厅 · 1.6 × 0.8m</small></span><span class="add-symbol">＋</span></button>
          <button class="tool-item" data-furniture="plant"><span class="tool-swatch swatch-plant">✳</span><span><b>绿植</b><small>装饰 · 0.5 × 0.5m</small></span><span class="add-symbol">＋</span></button>
        </div>
        <div class="rail-bottom">
          <button class="reference-button" id="referenceButton"><span>▧</span> 查看原始户型图 <span class="arrow">↗</span></button>
          <div class="source-note"><span class="source-dot"></span><span>基于户型图与全屋定制方案<br><b>尺寸为模型估算，可继续调整</b></span></div>
        </div>
      </aside>

      <section class="viewport-panel" aria-label="可交互三维户型">
        <div class="viewport-top">
          <div class="breadcrumb"><span>方案</span><span class="crumb-slash">/</span><b>空间总览</b></div>
          <div class="viewport-tools">
            <button class="icon-button" id="zoomOut" title="缩小">−</button>
            <span class="zoom-label" id="zoomLabel">100%</span>
            <button class="icon-button" id="zoomIn" title="放大">＋</button>
            <span class="tool-divider"></span>
            <button class="icon-button grid-button on" id="toggleGrid" title="切换网格">▦</button>
            <button class="icon-button" id="fullscreen" title="全屏">⛶</button>
          </div>
        </div>
        <div id="canvasHost">
          <canvas id="scene"></canvas>
          <div class="orientation"><span>N</span><i>↑</i></div>
          <div class="scene-tip"><span class="tip-cursor">✥</span> 拖动家具调整位置 <i>·</i> 滚轮缩放 <i>·</i> 按住拖拽旋转视角</div>
          <div class="dimension-tag"><span>⌗</span> 户型轮廓约 <b>9.5 × 14.4 m</b></div>
          <div class="selection-hint" id="selectionHint">点击家具即可选中并移动</div>
          <div class="loading" id="loading"><span class="loader"></span>正在生成空间模型…</div>
        </div>
        <div class="viewport-footer"><span><i class="live-dot"></i> 交互编辑已开启</span><span>视角 <b id="angleLabel">等轴测</b></span><span>单位 <b>米 / m</b></span><span class="footer-spacer"></span><span id="objectCount">12 件家具</span></div>
      </section>

      <aside class="right-panel">
        <div class="inspector-header"><div><span class="eyebrow">INSPECTOR</span><h2 id="inspectorTitle">空间信息</h2></div><button class="more-button" title="更多">···</button></div>
        <div id="spaceInspector">
          <div class="area-card">
            <div class="area-card-top"><span>建筑面积</span><span class="area-symbol">↗</span></div>
            <div class="area-value">约 128 <small>m²</small></div>
            <div class="area-sub">依据户型图估算 · 含阳台</div>
            <div class="area-bar"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
          </div>
          <div class="info-group">
            <div class="section-heading"><span>空间构成</span><button class="text-action" id="showRooms">查看全部</button></div>
            <div class="room-list" id="roomList"></div>
          </div>
          <div class="info-group features-group">
            <div class="section-heading"><span>设计要点</span></div>
            <div class="feature-row"><span class="feature-icon warm">⌂</span><span><b>客餐厅一体</b><small>通透动线 · 家庭共享空间</small></span></div>
            <div class="feature-row"><span class="feature-icon green">▥</span><span><b>全屋定制收纳</b><small>卧室衣柜 · 入户及餐边收纳</small></span></div>
            <div class="feature-row"><span class="feature-icon blue">▧</span><span><b>双阳台采光</b><small>自然光线 · 延伸生活场景</small></span></div>
          </div>
          <div class="help-card">          <span class="help-mark">?</span><span><b>快速操作</b><small>选中家具后可移动、旋转或删除<br>拖动场景可旋转观察视角</small></span></div>
        </div>
        <div id="objectInspector" class="object-inspector hidden">
          <div class="selected-preview" id="selectedPreview"><span>▰</span><b id="selectedName">沙发</b><small>可移动对象</small></div>
          <label class="control-label">名称<input id="objectName" type="text"></label>
          <div class="inspector-row"><label class="control-label">X 位置<input id="posX" type="number" step="0.1"></label><label class="control-label">Z 位置<input id="posZ" type="number" step="0.1"></label></div>
          <label class="control-label">旋转角度 <span class="input-value" id="rotationValue">0°</span><input id="rotationRange" type="range" min="0" max="359" value="0"></label>
          <div class="inspector-actions"><button class="button button-quiet" id="rotateObject">⟳ 旋转 90°</button><button class="button button-danger" id="deleteObject">删除</button></div>
          <div class="object-note">拖动场景中的物件可自由摆放，输入坐标可精确定位。</div>
        </div>
        <div class="right-panel-bottom"><span>DESIGNED FOR LIVING</span><span>v1.0</span></div>
      </aside>
    </section>
  </main>
  <div class="toast" id="toast" role="status"></div>
  <dialog id="referenceDialog" class="reference-dialog">
    <div class="dialog-head"><div><span class="eyebrow">SOURCE PLAN</span><h2>原始户型参考</h2></div><button class="icon-button" id="closeReference" aria-label="关闭">×</button></div>
    <p>根据提供的户型图与全屋定制图纸搭建。原图中的尺寸标注与方向存在镜像显示，模型采用估算尺寸，可在场景中继续调整。</p>
    <a class="source-pdf-link" href="./assets/full-home-customization.pdf" target="_blank" rel="noopener noreferrer"><span>PDF</span><span><b>全屋定制施工图</b><small>原始 14 页 PDF · 柜体与空间设计参考</small></span><i>↗</i></a>
    <img src="./assets/floor-plan-reference.jpeg" alt="上传的原始户型图">
  </dialog>
  <script type="module" src="./app.js"></script>
</body>
</html>

