## future improvments
## To realise by Patrick

- [x] [page 1] replace "Catch at sea" in the Title par "Catch at sea by Portuguese, Spanish, French, English and Irish fleets" in the title => Table of traduction ?
- [x] [page 1] display name of the geometry (not id), #153 
- [x] [page 1] display the prevalance (and not the prevalence class) when clicking on the geometry #153
- [ ] [page 1] translate 'prevalence'  and 'population status' in popup in the 4 languages
- [x] [Page1] replace basin_id by basin_name when clicking on the geometry #153
- [x] [page 1] change color for low prevalence: explorer dans "data-raw/bb-pgae1"  et changer code dans "R/mod_a_first_fct" pour `tm_ocean`
- [x] [page 1] change color for population status to avoid misinterpretation: explorer dans "data-raw/bb-pgae1"  et changer code dans "R/mod_a_first_fct" pour `tm_catchmment`

## Issue opened

- [ ] **15min** [page 1] Remove division from choices in page 1: https://github.com/inrae/diades.atlas/issues/152
- [ ] [Page 4] add a new period [1951-2000] to define  anthropogenic mortality #151
- [ ] [Page 4] increment of .1 rather 1 when using the mouse wheel #125

## Others

- [ ] [page 2] standardise with latin_name of the species (or everywhere local name if user prefer)  
- [ ] [All] add reference to reports, publication, ppt presentation for more details
- [ ] [All] add precautionary how-to-use to avoid in over-interpretation in the help popups
- [ ] [All] standardise name of species with latin_name (in italic) and local name to ease use for non-biologists. 
- [ ] [page 1] do not display geometries with "not recorded in the period" in catch at sea
- [ ] [Page 4] give order of magnitude for mortality in help popup
- [ ] [page 2} by default, present species by column

## Realised, to be merged in master

- [ ] [page 2] merge geometries to have the only 9 case studies #156 

## Realised  
- [x] [All] add a "for any feedback, contact  diades@inrae.fr" in the orange flag with the precautionary messages


## Proposals after Evora
Tab 1:

- [ ] - move IUCN statut table to pop-up associated with species
- [x] - remove map of prevalence by division  #152 
- [ ] - Replace div with a selectable layer with division contour 
- [ ]    - Overlay possible with ICES division limits only
- [ ]     - Overlay possible with Aquamap by species
- [ ] - add a selectable with the continental shelf appearing as a simple line
- [ ] - add in the popup of rectangle, the division name, the rectangle name, and the prevalence ( not the class)
- [x]    - `popup.vars` ? in the shape #153
- [ ] - shade the rectangle contour when no occurrence of any diadromous fish is recorded in the rectangle (or darken contour of rectangle when a least one diadromous fish is registered) 
- [ ] - test merging first classes of prevalence (to avoid highlighting rectangles with only catch of 1 fish, and one year
- [x] - Revise the Tagus geometry as a southern tributary is missing (Sorraia river)

## Figure of files, explanation of directories and cleaning

_facultative_

