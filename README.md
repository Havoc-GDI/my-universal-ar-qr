<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Markerless AR (Универсальный)</title>
  <script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>
  <script src="https://raw.githack.com/AR-js-org/AR.js/master/aframe/build/aframe-ar.js"></script>
  <style>
    html, body { margin: 0; padding: 0; overflow: hidden; height: 100%; background: #000; }
    .arjs-loader { display: none !important; }
  </style>
</head>
<body>
  <a-scene
    arjs="sourceType: webcam; debugUIEnabled: false;"
    renderer="logarithmicDepthBuffer: true;"
    vr-mode-ui="enabled: false"
    embedded
  >
    <a-box
      position="0 0 -1"
      rotation="0 45 0"
      color="hotpink"
      depth="0.3"
      height="0.3"
      width="0.3"
      animation="property: rotation; to: 0 360 0; loop: true; dur: 4000; easing: linear"
    ></a-box>

    <a-entity camera></a-entity>
  </a-scene>
</body>
</html>
