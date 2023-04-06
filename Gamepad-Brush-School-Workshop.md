<img width="19%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/affiches/montagne-format.webp"></img>
<img width="19%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/affiches/potager-format.webp"></img>
<img width="19%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/affiches/ile-format.webp"></img>
<img width="19%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/affiches/calme-format.webp"></img>
<img width="19%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/affiches/plaine-format.webp"></img>  


### Résumé d'un workshop de deux jours avec 5 étudiant.es de 2e années de design graphique.

Prérequis : 
Un workshop de 2 jours à été planifier avec 2 ami.es pour accompagner des étudiant.es de deuxième annnée de notre école à produire des cartes postales en risographie et presse typographique, mélant fleurs, images de fleurs, timbres florales et insultes. Ma contribution utilise ces mêmes composants mais dans l'objectif de créer une affiche dans un style carte postale champètre / paysage de vacances en souhaitant quelque chose de mal ou en exprimant une injonction au potentiel destinataire, tout cela à l'aide de sketch-2-print (moder pour l'occasion) & colorKineType_v2.

Chronologie des évènements :

- collecte de fleurs / timbres
- scanner ces objets
- ajout du sprite dans ColorKineType
- sauvegarde (avec plugin) de séquences de .png
- ajout dans sketch-2-print
- Composition par les étudiants

<img width="35%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/colorkinetype_z_bw.png"></img>

```js
function saveCurrentSet() {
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
        a.href = image.src
        a.download = i
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        i++;
        // 38 = keycode "ArrowUp", mimant l'effet d'appuyer sur la touche "fleche du haut" pour accéder à la lettre suivante.
        showLetter(38);
    
    }, 300)

}
```
La fonction ci-dessus permets d'obtenir des fichiers images (png/jpg/webp) comme visible dans les imprimés écran ci-dessous.
<img width="49%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/destra_yellow.png"></img>
<img width="49%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/garamond_pink.png"></img>

Zoom sur le "e" de la Garamond Italic générer avec une fleur aux pétales roses.
<img width="60%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/e_garamond_pink.png"></img>

!! ATTENTION !! la barre de téléchargement vient rogner des pixels de la fenêtre d'affichage, donc dans le cas d'un rechargement de la page sans supression de cette barre, la hauteur du client sera considérablement réduite, donc 100vh sans barre de téléchargement vaudrait 763px, 100vh avec = 706px. Pour éviter d'être affecté par ce problème, ma solution est d'utiliser une extension chrome nommé : "Always Clear Downloads in Chrome" qui permets de complétement desactiver l'apparition de ce bandeau.
<img width="100%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/download_bar.png"></img>
<img width="40%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/chrome_download.png"></img>

<img width="50%" src="https://github.com/rbottura/sketch-2-print/blob/main/doc_img/workshop/hugo_annote.png"></img>
1. Écran lcd en portrait pour un affichage plus ergonomique. 
2. Ordinateur personnel qui fait tourner colorkinetype, sketchr-2-print et une petite illustration manuel pour les commandes
3. Un étudiant des Beaux-Arts avec une manette de xbox 360 connecté au pc (2.)