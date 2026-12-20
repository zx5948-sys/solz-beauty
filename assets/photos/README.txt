SOLZ 실제 시술 사진 보관 폴더
==============================

이 폴더에는 실제 고객 시술 사진(시술 동의를 받은 사진)을 넣는 곳입니다.
현재 사이트에는 AI 생성 에디토리얼 무드 이미지와 벡터 무드 일러스트만 들어 있으며,
실제 시술 사진으로 오인될 수 있는 생성 이미지는 사용하지 않았습니다.

권장 사진 규격
- 가로 1200px 이상, 세로 1500px 내외(4:5 비율 권장)
- 파일 형식: .webp (권장) 또는 .jpg
- 파일 크기: 장당 300KB 이하 권장
- 예시 파일명: led-01.webp, lash-perm-01.webp, nail-01.webp, studio-01.webp

교체 방법
1. index.html의 "GALLERY" 섹션에서 <figure class="gallery-slot">...</figure> 부분을 찾습니다.
2. 아래처럼 이미지 태그로 바꿉니다.
   <figure class="gallery-slot" style="padding:0;border-style:solid;overflow:hidden;">
     <img src="assets/photos/led-01.webp" alt="SOLZ LED 속눈썹연장 실제 시술 사진" width="1200" height="1500" loading="lazy">
   </figure>
3. 각 서비스 페이지의 에디토리얼 무드 이미지를 실제 사진으로 바꿀 때는
   img의 src, alt, width, height를 사진에 맞게 수정하고,
   이미지 아래 "에디토리얼 무드 이미지..." 캡션 문구를 삭제하거나 실제 사진 설명으로 바꿉니다.

자세한 내용은 사이트 루트의 GUIDE.md를 참고하세요.
