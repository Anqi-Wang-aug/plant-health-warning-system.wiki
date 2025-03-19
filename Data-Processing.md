This section is about how I processed the dataset

# Dropped Features
I have to drop features that aren't related to plant health status. Such features are: 

- battery
- createdAt (as I decided to use timestamp as time indicator)
- bioname
- localname
- id

# New Features
- Estimated salinity (salinity): 0.55*conductivity
- energy ommited (from lightsource): 0.0079*light

Hopefully these new features would entail more information on the plant health status

# Other processing

Divided conductivity by 1000 to align with the conductivity unit (mm/cm) found in literatures
