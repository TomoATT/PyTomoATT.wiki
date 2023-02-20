# Download CRUST1.0
CRUST1.0 is a 1-by-1 degree global model of earth’s crust, which can be accessed at [IRIS-EMC](https://ds.iris.edu/ds/products/emc-crust10/). 

# Load model
The downloaded model is a netcdf file named as `CRUST1.0-vp.r0.1.nc`, which can be loaded using `xarray` module in Python.
```python
import xarray as xr
data = xr.open_dataset('CRUST1.0-vp.r0.1.nc')
```

# Extract 1D profile at grid points
We define a function to read 1D profile with depth and Vp at grid points
```python
def read_position(i, j):
    depth = np.array([
        data.variables['water_top'].values[i, j],
        data.variables['ice_top'].values[i, j],
        data.variables['upper_sediments_top'].values[i, j],
        data.variables['middle_sediments_top'].values[i, j],
        data.variables['lower_sediments_top'].values[i, j],
        data.variables['upper_crust_top'].values[i, j],
        data.variables['middle_crust_top'].values[i, j],
        data.variables['lower_crust_top'].values[i, j],
        data.variables['mantle_top'].values[i, j],
    ])*-1.
    index = np.where(np.logical_not(np.isnan(depth)))[0]
    vp_top = np.array([
        data.variables['water_vp'].values[i, j],
        data.variables['ice_vp'].values[i, j],
        data.variables['upper_sediments_vp'].values[i, j],
        data.variables['middle_sediments_vp'].values[i, j],
        data.variables['lower_sediments_vp'].values[i, j],
        data.variables['upper_crust_vp'].values[i, j],
        data.variables['middle_crust_vp'].values[i, j],
        data.variables['lower_crust_vp'].values[i, j],
        data.variables['mantle_vpn'].values[i, j],
    ])
    depth = depth[index]
    vp_top = vp_top[index]
    return depth, vp_top
```
- `i`, `j` are index of points.
- The key name is the same but replacing `vp` to `vs` for S-wave velocity model.
- `np.where(np.logical_not(np.isnan(depth)))[0]` remove non-existing layers.

# Save to `npz` file
```python
data_arr = np.empty([data.dims['latitude'], data.dims['longitude']], dtype=object)
for i, lat in enumerate(data.coords['latitude'].values):
    for j, lon in enumerate(data.coords['longitude'].values):
        dep, vp = read_position(i, j)
        data_dict = {'depth': dep, 'vp': vp}
        data_arr[i][j] = data_dict
np.savez('crust1.0-vp.npz', data=data_arr, lat=data.coords['latitude'].values, lon=data.coords['longitude'].values)
```