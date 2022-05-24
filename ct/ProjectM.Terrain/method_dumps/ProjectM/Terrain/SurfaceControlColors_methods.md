Type: SurfaceControlColors


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlColors
	static UnityEngine.Color32 op_Implicit(ProjectM.Terrain.SurfaceControlColors e)
		UnityEngine.Color32 local1 = e.Color
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlColors
	static ProjectM.Terrain.SurfaceControlColors op_Implicit(UnityEngine.Color32 e)
		System.Int32 local1 = e.rgba
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlColors
	System.Byte GetDominantChannelIndex()

		System.Byte byte = System.Math.Max()

		System.Byte byte2 = System.Math.Max()
		byte = byte2

		System.Byte byte3 = System.Math.Max()

		if (constant3 != byte3)

		    if (constant3 != byte3)
		        System.Boolean local7 = constant3 != byte3
		    else
		    else
		        ulong local9 = 0
		    endif
            
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlColors
	System.Byte GetWeakestChannel(System.Boolean includeEmptyChannels)

		System.Byte weakestChannel = ProjectM.Terrain.SurfaceUtilities.GetWeakestChannel()
		return weakestChannel



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlColors
	System.Byte GetChannelWeight(System.Byte channelIndex)

		if (channelIndex != constant1)

		    if (channelIndex != constant1)

		        if (channelIndex != constant1)

		            if (channelIndex != constant2)
		                ulong local2 = 0
		                return local2
		            endif
                    
		              = this.
		            return 
		        endif
                
		          = this.
		        return 
		    endif
            
		      = this.
		    return 
		endif
        
		return constant3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlColors
	System.Void SetChannelValue(System.Byte channelIndex, System.Byte weight)

		if (channelIndex != constant1)

		    if (channelIndex != constant1)

		        if (channelIndex != constant1)

		            if (channelIndex == constant2)
		                this. = weight
		                return
		            endif
                    
		            this. = weight
		            return
		        endif
                
		        this. = weight
		        return
		    endif
            
		    this.Color = weight
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlColors
	static UnityEngine.Color32 CreateChannelWeight(System.Byte channelIndex, System.Byte weight)

		if (channelIndex != constant1)

		    if (channelIndex != constant1)

		        if (channelIndex != constant1)
		            ulong local2 = 0

		            if (channelIndex != constant3)

		                [instruction error - managed method being called is null]
		                return local2
		            endif
                    

		            [instruction error - managed method being called is null]
		            return local2
		        endif
                
		    else
		        ulong local10 = 0
		        channelIndex = weight

		        [instruction error - managed method being called is null]
		        return local10
		    endif
            
		    ulong local13 = 0
		endif
        

		[instruction error - managed method being called is null]
		return local13



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlColors
	static ProjectM.Terrain.SurfaceControlColors FromInt(System.Int32 packedData)

		System.Int64 int64 = System.Convert.ToInt64(packedData) //(UInt32 value)
		return int64


