Type: SurfaceControlIndexes


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlIndexes
	static UnityEngine.Color32 op_Implicit(ProjectM.Terrain.SurfaceControlIndexes e)
		ulong local1 = 0
		System.Byte local2 = e.SurfaceIndex1
		System.Byte local3 = e.SurfaceIndex1
		System.Byte local4 = e.SurfaceIndex1
		local3 = local4

		[instruction error - managed method being called is null]
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlIndexes
	static ProjectM.Terrain.SurfaceControlIndexes op_Implicit(UnityEngine.Color32 e)
		System.Int32 local1 = e.rgba
		System.Int32 local2 = e.rgba
		return e



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlIndexes
	ProjectM.Terrain.SurfaceIndex GetSurfaceIndex(System.Byte channelIndex)

		if (channelIndex != constant1)

		    if (channelIndex != constant1)

		        if (channelIndex != constant1)

		            if (channelIndex == constant2)
		                System.Byte surfaceIndex4 = this.SurfaceIndex4
		                return surfaceIndex4
		            endif
                    
		            System.Byte surfaceIndex3 = this.SurfaceIndex3
		            return surfaceIndex3
		        endif
                
		        System.Byte surfaceIndex2 = this.SurfaceIndex2
		        return surfaceIndex2
		    endif
            
		    return constant3
		endif
        
		System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		argumentOutOfRangeException..ctor("Channel Index was out of range") //(String paramName)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlIndexes
	System.Void SetSurfaceIndex(System.Byte channelIndex, ProjectM.Terrain.SurfaceIndex surfaceIndex)

		if (channelIndex != constant1)

		    if (channelIndex != constant1)

		        if (channelIndex != constant1)

		            if (channelIndex == constant2)
		                this.SurfaceIndex4 = surfaceIndex
		                return
		            endif
                    
		            this.SurfaceIndex3 = surfaceIndex
		            return
		        endif
                
		        this.SurfaceIndex2 = surfaceIndex
		        return
		    endif
            
		    this.SurfaceIndex1 = surfaceIndex
		    return
		endif
        
		System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		argumentOutOfRangeException..ctor("Channel Index was out of range") //(String paramName)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlIndexes
	System.Nullable`1<System.Byte> FindChannelForIndex(System.Nullable`1<ProjectM.Terrain.SurfaceIndex> surfaceIndex)

		ProjectM.Terrain.SurfaceIndex value = .Value

		if (value != constant7)

		    ProjectM.Terrain.SurfaceIndex value2 = .Value

		    if (value2 != this.SurfaceIndex2)

		        ProjectM.Terrain.SurfaceIndex value3 = .Value

		        if (value3 != this.SurfaceIndex3)

		            ProjectM.Terrain.SurfaceIndex value4 = .Value

		            if (value4 != this.SurfaceIndex4)
		                ulong local6 = 0
		                return local6
		            endif
                    
		        else
		        else
		        else
		            ulong local7 = 0
		        endif
                
		        ulong local8 = 0

		        ..ctor(local7) //(T value)
		        return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlIndexes
	static ProjectM.Terrain.SurfaceControlIndexes FromInt(System.Int32 packedData)

		System.Int64 int64 = System.Convert.ToInt64(packedData) //(UInt32 value)
		return int64



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceControlIndexes
	System.Boolean IsAdditive()

		if (constant1 == 255)

		    if (this.SurfaceIndex2 == constant3)

		        if (this.SurfaceIndex3 == constant4)
		            System.Boolean local1 = this.SurfaceIndex4 != constant5
		            return local1
		        endif
                
		        return True


