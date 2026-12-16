# Reverdissement du Sahel : 27 ans de Landsat à Aguié, Tchadoua et Gangara (Niger)

Carte web interactive des tendances du NDVI de saison sèche de 1999 à 2026 dans trois communes de la région de Maradi (Niger), avec retrait de l'effet de la pluie et croisement avec un inventaire d'arbres. Les images sont traitées dans Google Earth Engine.

**Carte en ligne :** https://anaroua3201.github.io/reverdissement-maradi/

## Question

Le sud du Niger reverdit-il vraiment depuis la fin des années 1990 ? Si oui, est-ce seulement la pluie, ou aussi les arbres que les paysans laissent repousser dans leurs champs (régénération naturelle assistée, RNA) ?

## Zone d'étude

Communes d'Aguié (1 176 km²), Tchadoua (576 km²) et Gangara (279 km²), soit 2 031 km², d'après les limites OCHA/IGNN de 2023. C'est le même territoire que l'étude de Mamadou Boureima et al. (2019). Deux villages pionniers de la RNA servent de repères : Dan Saga et El Guiéza (Baggnian et al., 2021).

## Données

| Donnée | Source | Licence |
|---|---|---|
| Landsat 5, 7, 8 et 9, Collection 2 niveau 2, Tier 1 | USGS, via Google Earth Engine | Domaine public |
| CHIRPS v2 (`UCSB-CHG/CHIRPS/DAILY`) | Climate Hazards Center, via Google Earth Engine | Domaine public |
| Densité d'arbres à 100 m (Tucker et al., 2023) | ORNL DAAC, jeu n° 2117 | Conditions NASA Earthdata |
| Limites administratives du Niger (niveau 3) | OCHA / IGNN, HDX | CC-BY-IGO |

## Méthode

1. **Composites de saison sèche** (1er novembre au 28 février) : réflectance de surface, masque des nuages et des ombres (bits 1, 3 et 4 de `QA_PIXEL`), médiane, NDVI. En saison sèche, les cultures sont sèches et le vert restant vient surtout des ligneux (Brandt et al., 2020).
2. **Tendances** : pente de Sen et test de Mann-Kendall, sur les saisons comptant au moins 5 images (2011 exclue).
3. **Effet de la pluie** : régression du NDVI sur la pluie de mai à octobre de la saison précédente (CHIRPS), puis tendance des résidus (approche de type RESTREND).
4. **Écart entre capteurs** : les coefficients de Roy et al. (2016) ne sont pas utilisés, car le tutoriel Earth Engine les déclare dépassés pour la Collection 2. L'écart Landsat 7 / Landsat 8 a été mesuré directement (+0,013, médiane 2014-2020) et ajouté au NDVI avant 2014. Une correction forte (+0,023) sert de test de sensibilité.
5. **Tendances par pixel** : mêmes calculs à 30 m, saisons 2005-2026, UTM 32N.
6. **Lien avec les arbres** : tendances ramenées à la grille de 100 m de Tucker et al. (2023), puis comparées à la densité d'arbres (médianes par classe, corrélation de Spearman).
7. **Carte web** : OpenLayers 10 et Chart.js.

## Résultats

| Commune | Tendance brute | Tendance hors pluie |
|---|---|---|
| Aguié | +0,036 | +0,021 (p = 0,004) |
| Tchadoua | +0,031 | +0,017 (p = 0,004) |
| Gangara | +0,035 | +0,015 (p = 0,04) |

*NDVI de saison sèche par décennie, après correction de l'écart entre capteurs.*

- 98,6 % des pixels de 30 m montrent une hausse, et 96,3 % une hausse hors pluie.
- La pluie de mai à octobre augmente de +35 à +40 mm par décennie depuis 1981, et le NDVI y est nettement lié (r ≈ 0,7) : environ la moitié de la hausse s'explique par la pluie.
- Les seules baisses nettes se trouvent dans les forêts classées du sud-ouest, mises en culture sous contrat depuis 2001.
- La tendance hors pluie passe de +0,015 (moins de 5 arbres/ha) à +0,021 par décennie (plus de 50 arbres/ha). Le lien vient des petites couronnes (3 à 15 m²), donc des jeunes arbres.

## Limites

- La part hors pluie dépend de la correction de capteur : avec la correction forte, elle n'est plus significative à Gangara.
- Le lien avec les arbres est une association faible (rho ≈ 0,16), pas une preuve de cause. Les pixels voisins ne sont pas indépendants : aucune valeur de p n'est donnée pour ces corrélations.
- L'inventaire de Tucker et al. (2023) est une estimation unique (images 2002-2020), pas une série.
- Aucune image Landsat Tier 1 avant 1999 dans la zone ; rayures résiduelles de Landsat 7 sur les cartes par pixel.
- Pas de validation de terrain propre à ce projet.

## Structure du dépôt

```
index.html                    carte web
data/communes.geojson         limites et statistiques par commune (EPSG:4326)
data/villages.geojson         Dan Saga et El Guiéza
data/serie.csv                NDVI et pluie par saison et par commune
data/tendance_brute.png       tendance brute par pixel
data/tendance_hors_pluie.png  tendance hors pluie par pixel
data/meta.json                emprise des images
```

## Outils

Google Earth Engine (JavaScript), QGIS, GDAL, Python, OpenLayers, Chart.js, GitHub Pages.

## Références

- Baggnian, I., Adam, T. et Mahamane, A. (2021). Reverdissement du Centre-Sud du Niger. *Revue Marocaine des Sciences Agronomiques et Vétérinaires*, 9(1), 87-92. https://doaj.org/article/0e218a034fb2471792d4e148056f832e
- Brandt, M. et al. (2020). An unexpectedly large count of trees in the West African Sahara and Sahel. *Nature*, 587, 78-82.
- Mamadou Boureima et al. (2019). Dynamique paysagère et RNA dans les communes d'Aguié, Tchadoua et Gangara. *International Journal of Biological and Chemical Sciences*, 13(6), 2857-2873. https://ajol.info/index.php/ijbcs/article/view/192372/181488
- Tucker, C. et al. (2023). Sub-continental-scale carbon stocks of individual trees in African drylands. *Nature*, 615, 80-86. Données : https://daac.ornl.gov/cgi-bin/dsviewer.pl?ds_id=2117
- Google Earth Engine. *Landsat ETM+ to OLI Harmonization*. https://developers.google.com/earth-engine/tutorials/community/landsat-etm-to-oli-harmonization
- OCHA. *Niger – Subnational Administrative Boundaries*. https://data.humdata.org/dataset/niger-administrative-boundaries

## Auteur

Nourredine Anaroua Fodi, géomaticien. Projet personnel d'autoformation (2026), réalisé uniquement avec des données publiques.
