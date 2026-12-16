
<!-- README.md is generated from README.Rmd. Please edit that file -->

# roadtrafficdeaths <a href="https://pabsantos.github.io/roadtrafficdeaths/"><img src="man/figures/logo.png" align="right" height="139" alt="roadtrafficdeaths website" /></a>

<!-- badges: start -->

[![R-CMD-check](https://github.com/pabsantos/roadtrafficdeaths/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/pabsantos/roadtrafficdeaths/actions/workflows/R-CMD-check.yaml)
[![Lifecycle:
stable](https://img.shields.io/badge/lifecycle-stable-brightgreen.svg)](https://lifecycle.r-lib.org/articles/stages.html#stable)
<!-- badges: end -->

The goal of `roadtrafficdeaths` is to provide a dataset of death
certificates from road traffic crashes that happened in Brazil, from the
Brazilian Ministry of Health.

The dataset is provided in the `data.frame` format. To check each
variable, use `?rtdeaths`.

## Installation

You can install the current version of `roadtrafficdeaths` from
[GitHub](https://github.com/) with:

``` r
# install.packages("pak")
pak::pak("pabsantos/roadtrafficdeaths")
```

## Example

This is a basic example which shows how to use this package:

``` r
library(roadtrafficdeaths)

str(rtdeaths)
#> 'data.frame':    1080498 obs. of  23 variables:
#>  $ cid                : chr  "V789" "V099" "V234" "V892" ...
#>  $ cod_modal_vitima   : chr  "V7" "V0" "V2" "V8" ...
#>  $ modal_vitima       : chr  "Ônibus" "Pedestre" "Motocicleta" "Outros" ...
#>  $ cod_modal_outro    : chr  "8" "9" "3" "9" ...
#>  $ modal_outro        : chr  "Sem colisão" "Não especificado" "Automóvel" "Não especificado" ...
#>  $ data_ocorrencia    : Date, format: "1999-02-22" "1999-03-28" ...
#>  $ ano_ocorrencia     : num  1999 1999 1999 2011 2015 ...
#>  $ idade_vitima       : num  33 58 28 33 19 26 36 18 54 33 ...
#>  $ faixa_etaria_vitima: Factor w/ 17 levels "0 a 4 anos","5 a 9 anos",..: 7 12 6 7 4 6 8 4 11 7 ...
#>  $ sexo_vitima        : chr  "Masculino" "Feminino" "Masculino" "Masculino" ...
#>  $ escolaridade_vitima: chr  NA NA NA NA ...
#>  $ raca_vitima        : chr  "Parda" "Preta" "Parda" "Preta" ...
#>  $ ocup_cbo_vitima    : chr  "00034" "00612" "00004" "998999" ...
#>  $ estado_civil_vitima: chr  NA NA NA "solteiro" ...
#>  $ local_ocor         : chr  "saude" "hospital" "saude" "hospital" ...
#>  $ cod_municipio_ocor : chr  "270630" "270030" "270750" "354340" ...
#>  $ nome_regiao_ocor   : chr  "Nordeste" "Nordeste" "Nordeste" "Sudeste" ...
#>  $ cod_municipio_res  : chr  "270760" "270260" "270030" "351860" ...
#>  $ nome_regiao_res    : chr  "Nordeste" "Nordeste" "Nordeste" "Sudeste" ...
#>  $ nome_uf_ocor       : chr  "Alagoas" "Alagoas" "Alagoas" "São Paulo" ...
#>  $ nome_municipio_ocor: chr  "Palmeira dos Índios" "Arapiraca" "Porto Real do Colégio" "Ribeirão Preto" ...
#>  $ nome_uf_res        : chr  "Alagoas" "Alagoas" "Alagoas" "São Paulo" ...
#>  $ nome_municipio_res : chr  "Quebrangulo" "Feira Grande" "Arapiraca" "Guariba" ...
```

## Credits

The authors of this package would like to thank the authors of
[`microdatasus`](https://github.com/rfsaldanha/microdatasus):

> Saldanha, R. D. F., Bastos, R. R., & Barcellos, C. (2019).
> Microdatasus: pacote para download e pré-processamento de microdados
> do Departamento de Informática do SUS (DATASUS) (Version 1.0.0)
> \[Computer software\]. <https://doi.org/10.1590/0102-311X00032419>

## Citation

If you use this package, please cite as follow:

``` r
citation("roadtrafficdeaths")
#> To cite package 'roadtrafficdeaths' in publications use:
#> 
#>   Santos PAB, Saraiva JPM (2023). _roadtrafficdeaths: Road Traffic
#>   Deaths Data from Brazil_. R package version 0.8.0,
#>   https://github.com/pabsantos/roadtrafficdeaths,
#>   <https://pabsantos.github.io/roadtrafficdeaths/>.
#> 
#> A BibTeX entry for LaTeX users is
#> 
#>   @Manual{,
#>     title = {roadtrafficdeaths: Road Traffic Deaths Data from Brazil},
#>     author = {Pedro Augusto Borges Santos and João Pedro Melani Saraiva},
#>     year = {2023},
#>     note = {R package version 0.8.0, https://github.com/pabsantos/roadtrafficdeaths},
#>     url = {https://pabsantos.github.io/roadtrafficdeaths/},
#>   }
```
