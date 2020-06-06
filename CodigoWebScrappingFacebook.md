// Esta parte es para leer las reacciones de los usuarios (like, me encanta, etc)
// Inicio Parte que obtiene reacciones de usuario
var arrOfNames = []

function fillArrOfNames(limit){
    for (var i = 1; i <= limit; i++){
        arrOfNames[i-1] = document.querySelector(`#reaction_profile_browser > li:nth-child(${i}) > div > div > div > div._6a._5j0c > div:nth-child(2) > div > a`).innerText
    }
}


var classValueAngry = "_2p78 _2p7a _9-- img sp_izZH5h7b_O6_2x sx_44cdb6"
var classValueLike = "_2p78 _2p7a _9-- img sp_izZH5h7b_O6_2x sx_de38a1"
var classValueSad = "_2p78 _2p7a _9-- img sp_izZH5h7b_O6_2x sx_46fed5"
var classValueWow = "_2p78 _2p7a _9-- img sp_izZH5h7b_O6_2x sx_852edb"
var classValueHeart = "_2p78 _2p7a _9-- img sp_izZH5h7b_O6_2x sx_68112b"
var classValueHaha = "_2p78 _2p7a _9-- img sp_izZH5h7b_O6_2x sx_77d8f9"


function getReaction (name){
    for (var i = 1; i <= arrOfNames.length; i++){
        if (name == arrOfNames[i-1]){
            var reaction= document.querySelector(`#reaction_profile_browser > li:nth-child(${i}) > div > a > div > div > span > i`).classList.value
            searchReaction(arrOfNames[i-1], reaction)
        }

    }
}


function searchReaction (name, reaction){

    if (reaction == classValueAngry){
        console.log(name , "-> Angry")
    }
        if (reaction == classValueHeart){
        console.log(name , "-> Heart")
    }
    if (reaction == classValueLike){
        console.log(name , "-> Like")
    }
    if (reaction == classValueWow){
        console.log(name , "-> Wow")
    }
    if (reaction == classValueSad){
        console.log(name , "-> Sad")
    }
    if (reaction == classValueSad){
        console.log(name , "-> Haha")
    }
}



// Numero de Reacciones, cambiar el 20 por la cantidad que necesites
fillArrOfNames(20)

for (var i = 0; i <= 20; i++){
    getReaction(arrOfNames[i-1])
}

// Fin parte 1


// Parte 2
// Obtiene el nombre de quienes comentaron en los post, video, fotos, etc, recueda cambiar el estilo de la etiqueta <a >
var items = document.getElementsByClassName("_6qw4 md-opjjpmhoiojifppkkcdabiobhakljdgm_doc");
for (i = 0; i < items.length; i++) {
  console.log(items[i].text);
}




