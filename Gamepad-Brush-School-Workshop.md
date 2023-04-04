Résumé d'un workshop de deux jours avec 5 étudiants de 2e années de design graphique.

<img width="20%" alt="zoom sur l'image de montagne" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/closeUP_1.png"></img>

```js
function saveCurrentSet() {
    console.log("caracter index : " + caracterIndex);
    console.log(ListDataSets[currentSetValue])

    let i = 0;
    const renderCanvas = document.querySelector("#render_matter");

    var id = setInterval(() => {

        if (i >= ListDataSets[currentSetValue].jsondata.length) {

          clearInterval(id);
          return;
        }
    
        const dataURL = renderCanvas.toDataURL();

        const image = document.createElement("img");
        image.src = dataURL;
        var a = document.createElement('a');
        // console.log(image)
        a.href = image.src
        a.download = i
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        i++;
        
        showLetter(38);
    
    }, 300)

}
```


<img width="35%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/hugo_annote.png"></img>
