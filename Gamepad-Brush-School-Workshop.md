<img width="19%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/affiches/montagne-format.webp"></img>  
<img width="19%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/affiches/montagne-format.webp"></img>  
<img width="19%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/affiches/montagne-format.webp"></img>  
<img width="19%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/affiches/montagne-format.webp"></img>  

Résumé d'un workshop de deux jours avec 5 étudiants de 2e années de design graphique.

<img width="20%" alt="zoom sur l'image de montagne" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/closeUP_1.png"></img>


<img width="35%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/colorkinetype_z_bw.png"></img>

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
<img width="35%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/destra_yellow.png"></img>
<img width="35%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/garamond_pink.png"></img>

<img width="35%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/e_garamond_pink.png"></img>

<img width="35%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/download_bar.png"></img>

<img width="35%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/hugo_annote.png"></img>

<img width="35%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/ile.png"></img>