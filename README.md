## box filter, median filter 실습
### noise 및 kernel size를 조정해가며 실습해보세요!
---

### 원본 이미지에 salt & pepper noise 추가하기
``` python
# noise ratio 0~1 값으로 설정하여 노이즈 확률 설정 가능
def add_noise(image, noise_ratio):
```
![](/original_and_noisy_lena.png)

### 노이즈 사진을 median, box filter로 convolution하기

```python
# kernel_size parameter로 윈도우 사이즈 조정 가능
# padding = kernel // 2  : same padding 적용
median_filtering(image, kernel_size)
box_filtering(image, kernel_size)
```

![](/median_box_filtered_lena.png)

### PSNR이란?
PSNR(Peak Signal-to-Noise Ratio)은 원본 이미지와 처리된 이미지(예: 노이즈가 추가되거나 필터링된 이미지) 간의 품질 손실을 정량적으로 평가하는 데 사용되는 지표입니다. 주로 이미지 압축, 복원, 노이즈 제거 등의 분야에서 이미지 품질을 측정하는 데 활용됩니다.

PSNR은 먼저 두 이미지 간의 평균 제곱 오차(Mean Squared Error, MSE)를 계산한 후, 이를 기반으로 다음 공식에 따라 계산됩니다.

**1. 평균 제곱 오차 (MSE) 계산:**
$$
MSE = \frac{1}{HW} \sum_{i=0}^{H-1} \sum_{j=0}^{W-1} [I(i,j) - K(i,j)]^2
$$

*   $I(i,j)$ : original image $(i,j)$ pixel value
*   $K(i,j)$ : filtered image $(i,j)$ pixel value
*   $H$와 $W$는 이미지의 높이와 너비를 나타냅니다.

**2. PSNR 계산:**
$$
PSNR = 10 \cdot \log_{10} \left( \frac{MAX_I^2}{MSE} \right)
$$
여기서:
*   $MAX_I$ : image max value 예를 들어, 8비트 그레이스케일 이미지의 경우 255입니다.

PSNR 값은 데시벨(dB) 단위로 표현되며, **PSNR 값이 높을수록 처리된 이미지가 원본 이미지와 더 유사하며, 품질 손실이 적다는 것을 의미합니다.**


