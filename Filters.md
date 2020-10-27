### Filters summary
Filters have been derived following the procedure described in Southall et al. (2007), appendix A, Frequency-selective weighting, p. 500. These filters take into account the flattening of equal loudness perception at at high and low frequencies. Analogous to C-weighting used for weighting loud sounds as perceived by human ears, Southall et al. (2007) construct "M-weighting" curves suited for weighting the perception of loudness by marine mammals. Compared to filters based solely on the inverse absolute hearing threshold function (i.e. inverse hearing thresholds as in audiograms), M-weighting is flatter within the functional hearing range. M-weighting rolls-off at 12dB per octave (as does C-weighting), but contrary to C-weighting, the roll-of is symmetrical at both ends of the hearing range. Therefore, M-weighting results in less filtering at lower frequencies.

The procedure for computing an M-filter has been implemented as follows:

1. Determine the functional hearing range. This range has been define by Southall et al. (2007) as the range within -80dB of lowest threshold. For each species, if data can be obtained from the animal audiograms database, then the functional hearing range is computed from one or more combined audiograms. If no audiogram of the species is available, then the threholds are obtained from the functional hearing group estimated by Southall et al. (2007) table 2, p. 430.
2.

The following frequency selective weighting filters have been computed from [data in the animal audiograms database](animalaudiograms.museumfuernaturkunde.berlin/).

 Filters (A-weighting) have been derived from the inverse hearing function across frequencies between 20 Hz and 24 kHz, standardized at 0dB for the frequency range of best hearing.

Values have been interpolated from the auditory thresholds of the audiograms by applying a smoothing function ([loess](https://www.rdocumentation.org/packages/stats/versions/3.6.2/topics/loess))

* Values outside the hearing range (-80 dB) have to be eliminated (otherwise they would not be filtered). In cases were the audiogram does not cover the whole range, the hearing threshold curve in the audiogram has to be extrapolated to construct the filter 
* Equalization steps are spaced in 1 octave intervals (there are 10 octaves between 20Hz and 24kHz)
* A bass cutoff is applied at the end (-20dB) to remove frequencies which are lower than the lowest EQ band (20Hz).

**Filter implementation**

The filter is implemented using [sox](http://sox.sourceforge.net/). The sox function `equalizer` is called for each filter band. For all bands, the Q factor is set to 0.7 (almost 2 octaves) for a smoother filter curve.

**Testing the filters**

The filter was tested by applying it to a file containing 1 second of white noise. The result can be checked visually in the following FFT plots. **Note that the frequency axis of the plot is linear (instead of logarithmic as in the audiograms)**.

[Changelog](https://github.com/MfN-Berlin/HIP_Audio_Filters/wiki/Filters/_history)

### Filter descriptions

Algorithms for each filter can be checked by following the _Filter details_ link for each filter.
The filter steps are shown in blue. The result of applying the filter to 1 second of white noise is shown in grey.

| Name of filter | Description | Response |
|----------------|-------------|----------|
| Dummy filter   | A filter with flat gain (0dB) to illustrate the algorithm. The FFT on the right shows: the filter steps in **blue**, the result of applying the filter to 1 second of white noise in **grey**. [Filter details](https://github.com/MfN-Berlin/HIP_Audio_Filters/blob/master/notebook-home/Dummy.ipynb)| ![](https://github.com/MfN-Berlin/HIP_Audio_Filters/raw/master/notebook-home/data/dummy.png) Play: [white noise](https://github.com/MfN-Berlin/HIP_Audio_Filters/raw/master/notebook-home/data/whitenoise.wav)|
|Beluga (*Delphinapterus leucas*)| The animal audiograms database contains [69 audiograms](https://animalaudiograms.museumfuernaturkunde.berlin//advanced?order_by=vernacular_name_english&species=851318&taxon=851318&method=&publication=&facility=&from=&to=&medium=water&sex=&liberty=&lifestage=&duration_in_captivity_from=&duration_in_captivity_to=&sedated=&age_from=&age_to=&position=&distance_from=&distance_to=&threshold_from=&threshold_to=&tone=&staircase=&form=&constants=) of a belugas in water. [Filter details](https://github.com/MfN-Berlin/HIP_Audio_Filters/blob/master/notebook-home/Delphinapterus_leucas.ipynb)| ![](https://github.com/MfN-Berlin/HIP_Audio_Filters/raw/master/notebook-home/data/Delphinapterus_leucas.png) Play: [filtered white noise](https://github.com/MfN-Berlin/HIP_Audio_Filters/raw/master/notebook-home/data/ft_Delphinapterus_leucas.wav) |
|Harbour seal (*Phoca vitulina* and *P. vitulina vitulina*)| The animal audiograms database contains [44 audiograms](https://animalaudiograms.museumfuernaturkunde.berlin/advanced?order_by=vernacular_name_english&species=698422&taxon=698422&method=&publication=&facility=&from=&to=&medium=water&sex=&liberty=&lifestage=&duration_in_captivity_from=&duration_in_captivity_to=&sedated=&age_from=&age_to=&position=&distance_from=&distance_to=&threshold_from=&threshold_to=&tone=&staircase=&form=&constants=) of harbour seals in water. [Filter details](https://github.com/MfN-Berlin/HIP_Audio_Filters/blob/master/notebook-home/Phoca_vitulina.ipynb)| ![](https://github.com/MfN-Berlin/HIP_Audio_Filters/raw/master/notebook-home/data/Phoca_vitulina.png) Play: [filtered white noise](https://github.com/MfN-Berlin/HIP_Audio_Filters/raw/master/notebook-home/data/ft_Phoca_vitulina.wav)|
|Manatee (*Trichechus manatus*)| The animal audiograms database contains 2 audiograms of manatees in water, however, one audiogram is irregular (hearing damage?). Only [1 audiogram](https://animalaudiograms.museumfuernaturkunde.berlin/audiogram?ids=110) was used here. [Filter details](https://github.com/MfN-Berlin/HIP_Audio_Filters/blob/master/notebook-home/Trichechus_manatus.ipynb)|![](https://github.com/MfN-Berlin/HIP_Audio_Filters/raw/master/notebook-home/data/Trichechus_manatus.png) Play: [filtered white noise](https://github.com/MfN-Berlin/HIP_Audio_Filters/raw/master/notebook-home/data/ft_Trichechus_manatus.wav)|
|Orca (*Orcinus orca*)| The animal audiograms database contains [10 audiograms](https://animalaudiograms.museumfuernaturkunde.berlin/audiogram?ids=31,32,63,61,60,58,65,64,62,57) of orcas in water. [Filter details](https://github.com/MfN-Berlin/HIP_Audio_Filters/blob/master/notebook-home/Orcinus_orca.ipynb)|![](https://github.com/MfN-Berlin/HIP_Audio_Filters/raw/master/notebook-home/data/Orcinus_orca.png) Play: [filtered white noise](https://github.com/MfN-Berlin/HIP_Audio_Filters/raw/master/notebook-home/data/ft_Orcinus_orca.wav)|
|Pilot whale (*Globicephala melas*)| The animal audiograms database contains [1 audiogram](https://animalaudiograms.museumfuernaturkunde.berlin/audiogram?ids=51) of a pilot whale in water. [Filter details](https://github.com/MfN-Berlin/HIP_Audio_Filters/blob/master/notebook-home/Globicephala_melas.ipynb)|![](https://github.com/MfN-Berlin/HIP_Audio_Filters/raw/master/notebook-home/data/Globicephala_melas.png) Play: [filtered white noise](https://github.com/MfN-Berlin/HIP_Audio_Filters/raw/master/notebook-home/data/ft_Globicephala_melas.wav)|

