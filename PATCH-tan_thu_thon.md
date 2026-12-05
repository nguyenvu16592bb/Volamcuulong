# Patch kết nối 2 chiều — tan_thu_thon_3d_thieu_lam_vo_lam.html ⇄ SceneMap.html (v2 — auto-sync)

Repo: `nguyenvu16592bb/Volamcuulong`
File game: `tan_thu_thon_3d_thieu_lam_vo_lam.html` (1.837 dòng, head `e00947e8`)
File editor: `SceneMap.html` (cùng thư mục)
File map chính: `tan-thu-thon.map.json` (41 objects, bản mặc định Tân Thủ Thôn)
Trang chủ: `index.html` (chuyển thẳng vào game)

## Nguyên tắc auto-sync — chỉ sửa 1 file mỗi lần sửa map

- **Bản chính duy nhất là `tan-thu-thon.map.json`.** SceneMap sửa map xong chỉ
  cần cập nhật file này trên GitHub.
- **Game tải file `.json` này mỗi lần mở trang** (xem khối patch dưới), nên
  game tự đổi map theo file mới nhất — không cần sửa lại code game, không
  cần sửa lại SceneMap, không cần xuất lại file game.
- **SceneMap cũng tải file này** khi mở (bản nào có `updatedAt` mới hơn thì
  thắng so với bản trong localStorage), nên mở SceneMap trên máy khác vẫn
  thấy map mới nhất.
- Trên cùng 1 điện thoại/trình duyệt, sửa trong SceneMap rồi bấm
  **▶ Chơi trong Game** thì game đọc map từ localStorage ngay, không cần
  chờ đẩy GitHub.

## Patch game — chèn 1 lần duy nhất (không sửa dòng code gốc nào)

Mở `tan_thu_thon_3d_thieu_lam_vo_lam.html`, tìm dòng cuối `</body>` và chèn
khối dưới đây ngay trước nó:

```html
<script>
/* Volamcuulong — Map Link v2: auto-sync với tan-thu-thon.map.json */
(function(){
  var LS='volamcuulong_map_v1', M=null;
  function byType(t){ return M.objects.filter(function(o){return o.type===t;}); }
  function applyMap(){
    window.__VOLAM_MAP__=M;
    window.buildTanThuThonMap=function(){
      byType('gate').forEach(function(o){ createVillageGate(o.x,o.z,o.rotY||0); });
      byType('house_temple').forEach(function(o){ createVillageHouse(o.x,o.z,o.rotY||0,true); });
      byType('house').forEach(function(o){ createVillageHouse(o.x,o.z,o.rotY||0,false); });
      byType('well').forEach(function(o){ createVillageWell(o.x,o.z); });
      byType('stall').forEach(function(o){ createMarketStall(o.x,o.z,o.rotY||0); });
      byType('teleport').forEach(function(o){ createTeleportCircle(o.x,o.z); });
      byType('peach_tree').forEach(function(o){ createPeachBlossomTree(o.x,o.z,o.scale||1); });
      byType('green_tree').forEach(function(o){ createLushVillageTree(o.x,o.z,o.scale||1); });
      byType('rock').forEach(function(o){ createMossyRock(o.x,o.z,o.scale||1); });
      if(window.createBlossomParticles) createBlossomParticles();
    };
    window.spawnInitialMonsters=function(){
      M.objects.filter(function(o){ return o.type==='monster'||o.type==='monster_wood'; })
        .forEach(function(o){ spawnMonster(o.x,o.z,o.type==='monster_wood'); });
    };
  }
  function addEditButton(){
    window.addEventListener('load',function(){
      setTimeout(function(){
        var b=document.createElement('button');
        b.textContent='🗺️ Sửa Map';
        b.style.cssText='position:absolute;top:64px;right:10px;z-index:35;padding:8px 10px;border-radius:10px;border:1px solid #f59e0b;background:rgba(2,6,23,.85);color:#fde68a;font-weight:700;cursor:pointer;';
        b.onclick=function(){ try{ localStorage.setItem(LS,JSON.stringify(window.__VOLAM_MAP__)); }catch(e){} location.href='SceneMap.html'; };
        var vp=document.getElementById('viewport-16-9'); if(vp) vp.appendChild(b);
      },600);
    });
  }
  /* Ưu tiên: ?map= (link chia sẻ) > localStorage (vừa sửa) > file .json trên GitHub Pages */
  try{
    var q=new URLSearchParams(location.search).get('map');
    if(q) M=JSON.parse(decodeURIComponent(escape(atob(q.replace(/-/g,'+').replace(/_/g,'/')))));
    else { var raw=localStorage.getItem(LS); if(raw) M=JSON.parse(raw); }
  }catch(e){}
  if(M && Array.isArray(M.objects)){ applyMap(); addEditButton(); }
  /* Bọc window.onload: chờ tải file map.json mới nhất rồi mới chạy game.
     Nếu tải lỗi (mở file riêng lẻ, không có mạng) thì chạy game như cũ. */
  var origOnload=window.onload;
  window.onload=function(){
    fetch('tan-thu-thon.map.json',{cache:'no-store'}).then(function(r){ return r.ok?r.json():null; }).then(function(data){
      if(data && Array.isArray(data.objects)){
        var cur=(M&&M.updatedAt)||0;
        if((data.updatedAt||0)>=cur){ M=data; applyMap(); }
      }
      if(origOnload) origOnload();
    }).catch(function(){ if(origOnload) origOnload(); });
  };
  addEditButton();
})();
</script>
```

Vì sao khối này an toàn:
- Nó chạy **sau** script chính của game nhưng **trước** `window.onload`, và
  nó bọc lại `window.onload` gốc — game chỉ chạy sau khi đã tải xong (hoặc
  tải lỗi) file map.json, nên map mới luôn được dùng.
- Nếu không có map nào (không localStorage, không `?map=`, không tải được
  `.json`), game chạy y hệt bản gốc với map hard-code.
- Các loại vật SceneMap chưa có trong game gốc (`npc_master`,
  `player_start`, `glb`, `sprite`) được bỏ qua ở bản patch này; vị trí
  xuất hiện mặc định của game vẫn là (0,0). Muốn dùng GLB làm nhân vật
  trong game thì dùng nút "Nạp GLB" sẵn có của game.

## Cách upload lên GitHub (lần đầu)

### Cách A — Mình đẩy giúp (nhanh nhất, khỏi làm tay)
Bạn bấm **"Đẩy lên GitHub"** trong tin nhắn trước. Mình sẽ kiểm tra head
của repo trước rồi đẩy 5 file: `SceneMap.html`, `tan-thu-thon.map.json`,
`index.html`, `PATCH-tan_thu_thon.md` và file game đã chèn patch.
Sau đó bạn bật Pages 1 lần (xem dưới) là xong.

### Cách B — Tự upload trên điện thoại
1. Mở GitHub (app hoặc trình duyệt) → repo `nguyenvu16592bb/Volamcuulong`.
2. Bấm **Add file → Upload files** → chọn các file mình gửi
   (`SceneMap.html`, `tan-thu-thon.map.json`, `index.html`) → **Commit changes**.
   File game thì sửa bằng **Edit (bút chì)** rồi dán khối patch ở trên vào
   trước `</body>` → Commit.
3. Bật Pages (chỉ làm 1 lần): repo → **Settings → Pages** → Branch: `main`,
   Folder: `/ (root)` → **Save**. Chờ 1–2 phút.
4. Mở game: `https://nguyenvu16592bb.github.io/Volamcuulong/`
   Mở editor: `https://nguyenvu16592bb.github.io/Volamcuulong/SceneMap.html`

## Mỗi lần sửa map — chỉ 2 bước, game tự cập nhật

1. Mở `SceneMap.html` → sửa map (thêm/xóa/kéo vật) → bấm
   **Publish / Export → Lưu Map (.json)**. File `tan-thu-thon.map.json`
   sẽ tải về điện thoại (đã có sẵn `updatedAt` mới).
2. Lên GitHub repo → mở file `tan-thu-thon.map.json` → bấm **Edit (bút chì)**
   hoặc **Upload files** để thay bằng file mới vừa tải → **Commit changes**.
   (Hoặc gửi file `.json` đó cho mình, mình đẩy giúp.)

Xong. Mở lại game (tải lại trang) là thấy map mới — không cần động vào
`index.html`, file game hay SceneMap nữa.

Lưu ý: GitHub Pages có thể giữ bản cũ trong cache vài phút. Nếu tải lại
game mà chưa thấy map mới, chờ 1–2 phút rồi tải lại, hoặc mở SceneMap bấm
**↻ Đồng bộ từ GitHub** để kiểm tra bản trên GitHub đã mới chưa.
