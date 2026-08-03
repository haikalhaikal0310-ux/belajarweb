<b>Testing</b>
<P><i>noname</i></P>
<br>
Link Branch:
https://haikalhaikal0310-ux.github.io/tugas-belajar/

<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Game Puzzle Sederhana</title>

<style>
body{
    font-family: Arial, sans-serif;
    text-align: center;
    background: #f0f0f0;
}

h1{
    margin-top:20px;
}

#puzzle{
    width:306px;
    display:grid;
    grid-template-columns:repeat(3,100px);
    gap:3px;
    margin:20px auto;
}

.tile{
    width:100px;
    height:100px;
    background:#3498db;
    color:white;
    font-size:35px;
    font-weight:bold;
    display:flex;
    justify-content:center;
    align-items:center;
    cursor:pointer;
    border-radius:8px;
}

.empty{
    background:#ddd;
    cursor:default;
}

button{
    padding:10px 20px;
    font-size:16px;
}
</style>

</head>
<body>

<h1>Game Puzzle 3×3</h1>
<p>Susun angka dari 1 sampai 8.</p>

<div id="puzzle"></div>

<button onclick="acak()">Acak Puzzle</button>

<script>
let board = [1,2,3,4,5,6,7,8,""];

function tampilkan(){
    const puzzle = document.getElementById("puzzle");
    puzzle.innerHTML="";

    board.forEach((angka,index)=>{
        const kotak=document.createElement("div");
        kotak.className="tile";

        if(angka===""){
            kotak.classList.add("empty");
        }else{
            kotak.textContent=angka;
            kotak.onclick=()=>gerak(index);
        }

        puzzle.appendChild(kotak);
    });
}

function gerak(index){
    const kosong=board.indexOf("");

    const boleh=
    (index===kosong-1 && kosong%3!==0)||
    (index===kosong+1 && index%3!==0)||
    (index===kosong-3)||
    (index===kosong+3);

    if(boleh){
        [board[index],board[kosong]]=[board[kosong],board[index]];
        tampilkan();
        cekMenang();
    }
}

function acak(){
    for(let i=0;i<100;i++){
        let kosong=board.indexOf("");
        let pilihan=[];

        if(kosong%3!==0) pilihan.push(kosong-1);
        if(kosong%3!==2) pilihan.push(kosong+1);
        if(kosong>2) pilihan.push(kosong-3);
        if(kosong<6) pilihan.push(kosong+3);

        let acak=pilihan[Math.floor(Math.random()*pilihan.length)];
        [board[kosong],board[acak]]=[board[acak],board[kosong]];
    }

    tampilkan();
}

function cekMenang(){
    let benar=[1,2,3,4,5,6,7,8,""];

    if(JSON.stringify(board)===JSON.stringify(benar)){
        setTimeout(()=>{
            alert("Selamat! Kamu berhasil menyelesaikan puzzle.");
        },100);
    }
}

tampilkan();
</script>

</body>
</html>