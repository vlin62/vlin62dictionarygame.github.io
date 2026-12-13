# vlin62dictionarygame.github.io
The Dictionary Game (Hard Mode) - Ghost

<!DOCTYPE html>
<html lang="en">
<head>
    <link rel="stylesheet" href="style.css">
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ghost</title>
</head>
<body>

    <!--Word: Ghost. Ghosts float around. Some ghosts flicker while others move. -->


<svg width="1440" height="1024" viewBox="0 0 1440 1024" fill="none" xmlns="http://www.w3.org/2000/svg">
<rect width="1440" height="1024" fill="black"/>
<g id="Desktop - 1" clip-path="url(#clip0_0_1)">
<rect width="1440" height="1024" fill="black"/>



<g id="Ghost-up">
  <!-- body -->
  <g id="Ellipse 2" filter="url(#filter0_f_0_1)">
    <ellipse cx="1049.5" cy="496.5" rx="70.5" ry="308.5" fill="url(#paint8_linear_0_1)"/>
  </g>
  
  <!-- eyes  -->
  <ellipse cx="1028" cy="320" rx="6.5" ry="10.5" fill="white"/>
  <ellipse cx="1071" cy="320" rx="6.5" ry="11" fill="white"/>
</g>




<g id="Ghost-right">
<!--Ghost that moves to the right-->
<ellipse id="Ellipse 26" cx="649" cy="656.5" rx="67" ry="320.5" fill="url(#paint0_linear_0_1)"/>
<ellipse id="Ellipse 10" cx="626.5" cy="503" rx="6.5" ry="9" fill="white"/>
<ellipse id="Ellipse 11" cx="679.5" cy="503" rx="6.5" ry="9" fill="white"/>
</g>



<g id="Ghost-eyes">
<!--Ghost stays in place and just stares.-->
<ellipse id="Ellipse 27" cx="346.5" cy="785" rx="102.5" ry="300" fill="url(#paint9_linear_0_1)"/>
<ellipse id="Ellipse 30" cx="310.7" cy="624.365" rx="13" ry="22.5" fill="#D9D9D9"/>
<ellipse id="Ellipse 29" cx="383.7" cy="624.365" rx="13" ry="22.5" fill="#D9D9D9"/>
</g>
</g>



<!--Background ghosts : they have no eyes and only flicker-->

<ellipse id="Back-ghost-4" opacity="0.5" cx="1166.5" cy="363" rx="30.5" ry="178" fill="url(#paint3_linear_0_1)"/>
<!--Located on the top right, the most left of the 2 background ghosts-->
<ellipse id="Back-ghost-3" opacity="0.5" cx="180.5" cy="826" rx="30.5" ry="178" fill="url(#paint4_linear_0_1)"/>
<!--Located on the bottom left-->
<ellipse id="Back-ghost-2" opacity="0.5" cx="210.5" cy="418" rx="30.5" ry="178" fill="url(#paint5_linear_0_1)"/>
<!--Located on the top left-->
<ellipse id="Back-ghost-1" opacity="0.5" cx="1270" cy="479" rx="30.5" ry="178" fill="url(#paint6_linear_0_1)"/>
<!--Located on the top right, the most right background ghosts-->
<ellipse id="Back-ghost-5" opacity="0.5" cx="800" cy="334" rx="30.5" ry="178" fill="url(#paint0_linear_39_7)"/>
<!--Located in the top middle-->






<defs>
<filter id="filter0_f_0_1" x="975" y="170" width="149" height="660" filterUnits="userSpaceOnUse" color-interpolation-filters="sRGB">
<feFlood flood-opacity="0" result="BackgroundImageFix"/>
<feBlend mode="normal" in="SourceGraphic" in2="BackgroundImageFix" result="shape"/>
<feGaussianBlur stdDeviation="2" result="effect1_foregroundBlur_0_1"/>
</filter>
<linearGradient id="paint0_linear_0_1" x1="649" y1="336" x2="649" y2="977" gradientUnits="userSpaceOnUse">
<stop stop-color="#737373"/>
<stop offset="1" stop-color="#D9D9D9" stop-opacity="0"/>
</linearGradient>
<linearGradient id="paint3_linear_0_1" x1="1166.5" y1="185" x2="1166.5" y2="541" gradientUnits="userSpaceOnUse">
<stop stop-color="#737373"/>
<stop offset="1" stop-color="#D9D9D9" stop-opacity="0"/>
</linearGradient>
<linearGradient id="paint4_linear_0_1" x1="180.5" y1="648" x2="180.5" y2="1004" gradientUnits="userSpaceOnUse">
<stop stop-color="#737373"/>
<stop offset="1" stop-color="#D9D9D9" stop-opacity="0"/>
</linearGradient>
<linearGradient id="paint5_linear_0_1" x1="210.5" y1="240" x2="210.5" y2="596" gradientUnits="userSpaceOnUse">
<stop stop-color="#737373"/>
<stop offset="1" stop-color="#D9D9D9" stop-opacity="0"/>
</linearGradient>
<linearGradient id="paint6_linear_0_1" x1="1270" y1="301" x2="1270" y2="657" gradientUnits="userSpaceOnUse">
<stop stop-color="#737373"/>
<stop offset="1" stop-color="#D9D9D9" stop-opacity="0"/>
</linearGradient>
<linearGradient id="paint8_linear_0_1" x1="1049.5" y1="188" x2="1049.5" y2="805" gradientUnits="userSpaceOnUse">
<stop stop-color="#737373"/>
<stop offset="1" stop-color="#D9D9D9" stop-opacity="0"/>
</linearGradient>
<linearGradient id="paint9_linear_0_1" x1="346.5" y1="485" x2="346.5" y2="1085" gradientUnits="userSpaceOnUse">
<stop stop-color="#737373"/>
<stop offset="1" stop-color="#D9D9D9" stop-opacity="0"/>
</linearGradient>
<linearGradient id="paint0_linear_39_7" x1="800" y1="156" x2="800" y2="512" gradientUnits="userSpaceOnUse"><stop stop-color="#737373"/>
<stop offset="1" stop-color="#D9D9D9" stop-opacity="0"/>
</linearGradient>
<clipPath id="clip0_0_1">
<rect width="1440" height="1024" fill="white"/>
</clipPath>
</defs>
</svg>

<!--js to make ghosts stop moving when clicking ghost-eyes-->
<script>
  const ghostEyes = document.getElementById('Ghost-eyes');
  const svgScene = document.querySelector('svg');

  ghostEyes.addEventListener('click', () => {
    svgScene.classList.toggle('paused');
  });
</script>


</body>
</html>
