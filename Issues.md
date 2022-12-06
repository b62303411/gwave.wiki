## Normal Calculation:

When the direction of the wave is perfectly aligned on the x-axis. The normal appear somewhat ok. 

![unknown_2022 12 06-08 32](https://user-images.githubusercontent.com/17011078/205929118-189ffb8a-7906-41f7-ae03-97fdead7de37.png)

However, when aligned along the z-axis.  The normal seems completely broken. 

![unknown_2022 12 06-08 31](https://user-images.githubusercontent.com/17011078/205929282-7a5b2b99-58fc-4d9f-acb4-2b9907c4f377.png)

The resulting normals on the z-axis are as if the z-plane was completely flat. 

## Tangent
![math-20221206](https://user-images.githubusercontent.com/17011078/205942357-e0dc2569-96b7-42ee-a383-82aae41b8878.svg)

![image](https://user-images.githubusercontent.com/17011078/205930850-a583b932-90e5-4c44-bf94-f1342ee96f49.png)

## Binormal



![math-20221206 (1)](https://user-images.githubusercontent.com/17011078/205943363-d736abe2-e4e1-43d5-a203-6698084afd50.svg)

![image](https://user-images.githubusercontent.com/17011078/205931389-bdb89e8a-51b1-456d-84e0-5f7355a7ebf9.png)


Found the issue, but now that the formula is properly applied, the texture now seems to be failing.

![unknown_2022 12 06-10 00](https://user-images.githubusercontent.com/17011078/205948059-6914f47f-12b3-4be1-bc2d-29443dd8b6d6.png)

When viewed from above, everything looks ok, but when looking at a steeper angle, there is a strange clipping,  the behavior is the same regardless of the wave alignment z - x; the difference between the two was fixed when addressing the error in the binormal graph.

![unknown_2022 12 06-10 09](https://user-images.githubusercontent.com/17011078/205949675-a9e7c0ea-bb3f-4ae5-8fee-a77d2bb1ef14.png)

and when applying the texture, everything goes to black, which leads me to believe that there is an error with the y components of the equations.

## Normal From Height
### View From Above
![unknown_2022 12 06-11 31](https://user-images.githubusercontent.com/17011078/205968756-86d3e817-3a8c-4d2b-8e76-7a56f741cc21.png)
### View From Horizontal view
![unknown_2022 12 06-11 43](https://user-images.githubusercontent.com/17011078/205971758-6e41e074-965c-4d48-b84b-0e603a7b4aab.png)

## Multiple waves, normal from the graph, no tangent. 
### View From Above
![unknown_2022 12 06-11 25](https://user-images.githubusercontent.com/17011078/205967777-59e0ac23-c062-46f4-ada3-9c03dbe2d9b3.png)
### View From a Horizontal view
![unknown_2022 12 06-11 36](https://user-images.githubusercontent.com/17011078/205970362-9f99c059-ac34-44a3-ac8b-efc75c1d972a.png)

## Tangent experiment
![image](https://user-images.githubusercontent.com/17011078/205967289-3b8ed644-01ec-40fe-aac2-517961b5041b.png)


## Derive normal from Height vs Formula.

There is a discrepancy expected between eh two results. The discreet approximation relies on the geometry calculation over discreet data of the vertices.
The equation derivatives should provide exact results how. Ever im not 100% confident in my results due to the strange white patch. 

### Normal from height Tangent
`
void Unity_NormalFromHeight_Tangent(float In, out float3 Out)
{
    float3 worldDirivativeX = ddx(Position * 100);
    float3 worldDirivativeY = ddy(Position * 100);
    float3 crossX = cross(TangentMatrix[2].xyz, worldDirivativeX);
    float3 crossY = cross(TangentMatrix[2].xyz, worldDirivativeY);
    float3 d = abs(dot(crossY, worldDirivativeX));
    float3 inToNormal = ((((In + ddx(In)) - In) * crossY) + (((In + ddy(In)) - In) * crossX)) * sign(d);
    inToNormal.y *= -1.0;
    Out = normalize((d * TangentMatrix[2].xyz) - inToNormal);
    Out = TransformWorldToTangent(Out, TangentMatrix);
}`
### Normal from height World
void Unity_NormalFromHeight_World(float In, out float3 Out)
{
    float3 worldDirivativeX = ddx(Position * 100);
    float3 worldDirivativeY = ddy(Position * 100);
    float3 crossX = cross(TangentMatrix[2].xyz, worldDirivativeX);
    float3 crossY = cross(TangentMatrix[2].xyz, worldDirivativeY);
    float3 d = abs(dot(crossY, worldDirivativeX));
    float3 inToNormal = ((((In + ddx(In)) - In) * crossY) + (((In + ddy(In)) - In) * crossX)) * sign(d);
    inToNormal.y *= -1.0;
    Out = normalize((d * TangentMatrix[2].xyz) - inToNormal);
}
https://docs.unity3d.com/Packages/com.unity.shadergraph@6.9/manual/Normal-From-Height-Node.html

## SSR ( Screen Reflection ) 
### ON
![unknown_2022 12 06-12 43](https://user-images.githubusercontent.com/17011078/205985759-e166d321-db3a-49b2-aade-8b8bfce95559.png)
### OFf
![unknown_2022 12 06-12 41](https://user-images.githubusercontent.com/17011078/205985835-b2dc71ce-795a-4585-a709-00b640926078.png)


## Height VS Derivatives
![unknown_2022 12 06-12 50](https://user-images.githubusercontent.com/17011078/205985694-7b52ebb7-74f6-46c7-83e4-df47a95616ab.png)
![unknown_2022 12 06-12 51](https://user-images.githubusercontent.com/17011078/205985717-46f90a19-c5e5-46ff-abd0-7da4a256a3b5.png)
