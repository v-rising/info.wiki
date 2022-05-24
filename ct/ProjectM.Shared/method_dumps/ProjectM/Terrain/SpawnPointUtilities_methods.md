Type: SpawnPointUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SpawnPointUtilities
	static System.Void FillAndSpreadOutPointsAroundCenter(Unity.Collections.NativeArray`1<Unity.Mathematics.float3> points, Unity.Mathematics.float3 center, System.Single pointRadius)
		System.Int32 m_Length = points.m_Length
		ulong local8 = 0

		if ( > 0)
		    System.Single single = center.z
		    ulong local12 = 0
		    System.Int32 1 = 1
		    ulong local13 = 0
		     -= local8

		    if (1 > 0)
		        System.Int32 0 = 0
		        local8 += 1
		        local12 += 1
		        local13 += 1
		        center.z = pointRadius
		    endif
            
		endif
        
		return


