Welcome to my FetalMRI wiki!

![\Large x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}](https://latex.codecogs.com/svg.latex?\Large&space;x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}) 

![\Large \int_{0}^{R}\frac{1}{\alpha*x+1}dx = \int_{0}^{R}\frac{R-x}{R}dx = \frac{R}{2}](https://latex.codecogs.com/svg.image?\int_{0}^{R}\frac{1}{\alpha*x&plus;1}dx&space;=&space;\int_{0}^{R}\frac{R-x}{R}dx&space;=&space;\frac{R}{2}) 

![\Large \frac{ln(\alpha*R+1)}{\alpha} = \frac{R}{2}](https://latex.codecogs.com/svg.image?\frac{ln(\alpha*R&plus;1)}{\alpha}&space;=&space;\frac{R}{2})

![\Large \alpha = \frac{c}{R}](https://latex.codecogs.com/svg.image?\alpha&space;=&space;\frac{c}{R})

![\Large ln(c+1)=c/2](https://latex.codecogs.com/svg.image?ln(c&plus;1)=c/2)

![\Large c=-2\text{W}_{-1}\left(-\frac{1}{2e^{\frac{1}{2}}}\right)-1](https://latex.codecogs.com/svg.image?c=-2\text{W}_{-1}\left(-\frac{1}{2e^{\frac{1}{2}}}\right)-1)

Lambert W Function

![\Large \alpha \approx \frac{2.512862}{R}](https://latex.codecogs.com/svg.image?\alpha&space;\approx&space;\frac{2.512862}{R})

![\Large \int_{0}^{R}e^{-\delta*x^2}dx = \frac{R}{2}](https://latex.codecogs.com/svg.image?\int_{0}^{R}e^{-\delta*x^2}dx&space;=&space;\frac{R}{2})

![\Large \int_{0}^{\infty}e^{-\delta*x^2}dx = \frac{1}{2}*\sqrt{\frac{\pi}{\delta}} \approx \frac{R}{2}](https://latex.codecogs.com/svg.image?\int_{0}^{\infty}e^{-\delta*x^2}dx&space;=&space;\frac{1}{2}*\sqrt{\frac{\pi}{\delta}}&space;\approx&space;\frac{R}{2})

![\Large \delta \approx \frac{\pi}{R^2}](https://latex.codecogs.com/svg.image?\delta&space;\approx&space;\frac{\pi}{R^2})

# MONAIfbs
[ReadMe 翻译](./monaifbs-readme)

# NiftyMIC
[ReadMe 翻译](./niftymic-readme)

[本地安装](./niftymic-installation)

[虚拟机安装](./niftymic-virtualbox)

[3D重建命令参数](./reconstruction-pipeline-help)

# UNet
## import instance.csv from FetalMRIsqlite3.db
```
SELECT * FROM instance
ORDER BY PseudoAcc, SeriesNumber, InstanceNumber
```
## import marked_state2.csv from FetalMRIsqlite3.db
```
SELECT * FROM instance
WHERE State=2
ORDER BY PseudoAcc, SeriesNumber, InstanceNumber
```
## resize, flip left-right, flip up-down, rotate 90
```
state2_augmentation.ipynb
```