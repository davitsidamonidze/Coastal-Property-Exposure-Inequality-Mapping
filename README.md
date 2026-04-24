# Coastal-Property-Exposure-Inequality-Mapping
europe-coastal-risk-inequality Copernicus/OpenStreetMap data later spatial vulnerability inequality analysis
import pandas as pd
import matplotlib.pyplot as plt

data=pd.DataFrame({
'country':['France','Spain','Italy','Portugal'],
'coastal_risk':[0.78,0.66,0.71,0.59],
'housing_prices':[4300,3100,3900,2500]
})

data['exposure_index']=data.coastal_risk*data.housing_prices

plt.bar(data.country,data.exposure_index)
plt.title('Coastal Exposure Inequality')
plt.show()
