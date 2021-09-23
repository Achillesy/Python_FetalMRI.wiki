Welcome to my FetalMRI wiki!

![\Large f_1(x) = \frac{R-x}{R}](https://latex.codecogs.com/svg.image?f_1(x)&space;=&space;\frac{R-x}{R})

![\Large f_2(x) = \frac{1}{\alpha x+1}](https://latex.codecogs.com/svg.image?f_2(x)&space;=&space;\frac{1}{\alpha&space;x&plus;1})

![\Large f_3(x) = e^{-\delta x^2}](https://latex.codecogs.com/svg.image?f_3(x)&space;=&space;e^{-\delta&space;x^2})

![\Large \int_{0}^{R}f_1(x)dx = \int_{0}^{R}\frac{R-x}{R}dx = \frac{R}{2}](https://latex.codecogs.com/svg.image?\int_{0}^{R}f_1(x)dx&space;=&space;\int_{0}^{R}\frac{R-x}{R}dx&space;=&space;\frac{R}{2})

![\Large \int_{0}^{R}f_2(x)dx = \int_{0}^{R}\frac{1}{\alpha x+1}dx = \frac{ln(\alpha R+1)}{\alpha}](https://latex.codecogs.com/svg.image?\int_{0}^{R}f_2(x)dx&space;=&space;\int_{0}^{R}\frac{1}{\alpha&space;x&plus;1}dx&space;=&space;\frac{ln(\alpha&space;R&plus;1)}{\alpha})

![\Large \frac{ln(\alpha R+1)}{\alpha} = \frac{R}{2}](https://latex.codecogs.com/svg.image?\frac{ln(\alpha&space;R&plus;1)}{\alpha}&space;=&space;\frac{R}{2})

![\Large \alpha = \frac{c}{R}](https://latex.codecogs.com/svg.image?\alpha&space;=&space;\frac{c}{R})

![\Large ln(c+1)=c/2](https://latex.codecogs.com/svg.image?ln(c&plus;1)=c/2)

![\Large c=-2{W}_{-1}(-\frac{1}{2e^{\frac{1}{2}}})-1](https://latex.codecogs.com/svg.image?c=-2{W}_{-1}(-\frac{1}{2e^{\frac{1}{2}}})-1)

Lambert W Function

![\Large \alpha \approx \frac{2.512862}{R}](https://latex.codecogs.com/svg.image?\alpha&space;\approx&space;\frac{9.3467}{R})

![\Large \int_{0}^{R}f_3(x)dx = \int_{0}^{R}e^{-\delta*x^2}dx \approx \int_{0}^{\infty}e^{-\delta*x^2}dx = \frac{1}{2}\sqrt{\frac{\pi}{\delta}}](https://latex.codecogs.com/svg.image?\int_{0}^{R}f_3(x)dx&space;=&space;\int_{0}^{R}e^{-\delta*x^2}dx&space;\approx&space;\int_{0}^{\infty}e^{-\delta*x^2}dx&space;=&space;\frac{1}{2}\sqrt{\frac{\pi}{\delta}})

![\Large \frac{1}{2} \sqrt{\frac{\pi}{\delta}} \approx \frac{R}{2}](https://latex.codecogs.com/svg.image?\frac{1}{2}&space;\sqrt{\frac{\pi}{\delta}}&space;\approx&space;\frac{R}{2})

![\Large \delta \approx \frac{\pi}{R^2}](https://latex.codecogs.com/svg.image?\delta&space;\approx&space;\frac{4\pi}{R^2})


# MONAIfbs
[ReadMe 翻译](./monaifbs-readme)

# NiftyMIC
[ReadMe 翻译](./niftymic-readme)

[本地安装](./niftymic-installation)

[虚拟机安装](./niftymic-virtualbox)

[3D重建命令参数](./reconstruction-pipeline-help)

# UNet
## export instance.csv from FetalMRIsqlite3.db
```
SELECT * FROM instance
ORDER BY PseudoAcc, SeriesNumber, InstanceNumber
```
## export marked_state2.csv from FetalMRIsqlite3.db
```
SELECT * FROM instance
WHERE State=2
ORDER BY PseudoAcc, SeriesNumber, InstanceNumber
```
## resize, flip left-right, flip up-down, rotate 90
```
/v5/state2_augmentation.ipynb
```