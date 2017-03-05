There are difference "texture" maps. The position on a map is given in UV directions.

# Texture Maps  / Color Maps

 * Can be gif, jpg, png, and other formats. 
 * `R_2 -> (R,G,B)` or `R_2 -> (R,G,B,A)`
 * Can be applied/mapped to different channels (ambient, diffuse, specular, etc)

# Bump Maps

 * These change the height of a point, without changing the outline
 * `R2 -> 0..1`, 0.5 is no change

# Displacement Maps

 * These displace points, and are more expensive
 * `R2 -> (0..1,0..1,0..1)`, often use RGB channels

# Normal Maps

 * These give changes to the normals, on a point by point basis
 * `R2 -> (0..1,0..1,0..1)`, often use RGB channels

# Transparency Map

 * `R2 -> alpha channel (0..1)`

# Links

 * https://www.pluralsight.com/blog/film-games/understanding-difference-texture-maps
 * http://www.digitaltutors.com/tutorial/713-CG101-Texturing
 * https://www.reallusion.com/iClone/help/iclone3/15_Multiple_Channel_Texture_Mapping/Types_of_maps.htm