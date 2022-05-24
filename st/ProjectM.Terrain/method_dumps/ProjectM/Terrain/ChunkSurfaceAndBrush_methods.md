Type: ChunkSurfaceAndBrush


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSurfaceAndBrush
	System.Void .ctor(ProjectM.Terrain.ChunkSurface surface, ProjectM.Terrain.ChunkSurfaceBrush surfaceBrush)

		base..ctor()
		this.Surface = surface
		this.SurfaceBrush = surfaceBrush



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSurfaceAndBrush
	System.Boolean Equals(System.Object obj)

		if (obj == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		System.Boolean boolean = ProjectM.Terrain.ChunkSurfaceAndBrush.Equals()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSurfaceAndBrush
	System.Boolean Equals(ProjectM.Terrain.ChunkSurfaceAndBrush other)

		System.Boolean boolean = ProjectM.Terrain.ChunkSurfaceAndBrush.Equals(this, other) //(ChunkSurfaceAndBrush lhs, ChunkSurfaceAndBrush rhs)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSurfaceAndBrush
	System.Int32 GetHashCode()
		ProjectM.Terrain.ChunkSurfaceBrush surfaceBrush = this.SurfaceBrush
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(surfaceBrush, local3) //(Object x, Object y)
		ulong local5 = 0

		if (boolean != False)
		else
		    ProjectM.Terrain.ChunkSurfaceBrush surfaceBrush2 = this.SurfaceBrush

		    System.Int32 hashCode = surfaceBrush2.GetHashCode()
		endif
        
		ProjectM.Terrain.ChunkSurface surface = this.Surface
		ulong local10 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(surface, local10) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_18180A1CD
        endif
		ProjectM.Terrain.ChunkSurface surface2 = this.Surface

		System.Int32 hashCode2 = surface2.GetHashCode()

		INSN_18180A1CD:
		System.Int64 local14 = surface2 * 31
		local14 += hashCode2
		return local14
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSurfaceAndBrush
	static System.Boolean op_Equality(ProjectM.Terrain.ChunkSurfaceAndBrush lhs, ProjectM.Terrain.ChunkSurfaceAndBrush rhs)

		System.Boolean boolean = ProjectM.Terrain.ChunkSurfaceAndBrush.Equals(lhs, rhs) //(ChunkSurfaceAndBrush lhs, ChunkSurfaceAndBrush rhs)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSurfaceAndBrush
	static System.Boolean op_Inequality(ProjectM.Terrain.ChunkSurfaceAndBrush lhs, ProjectM.Terrain.ChunkSurfaceAndBrush rhs)

		System.Boolean boolean = ProjectM.Terrain.ChunkSurfaceAndBrush.Equals(lhs, rhs) //(ChunkSurfaceAndBrush lhs, ChunkSurfaceAndBrush rhs)
		System.Boolean local4 = boolean == False
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSurfaceAndBrush
	static System.Boolean Equals(ProjectM.Terrain.ChunkSurfaceAndBrush lhs, ProjectM.Terrain.ChunkSurfaceAndBrush rhs)
		System.Boolean local2 = lhs == 0
		System.Boolean local3 = rhs == 0

		if (local3 == local2)

		    if (lhs != 0)

		        if (rhs != 0)
		            ProjectM.Terrain.ChunkSurface surface = rhs.Surface
		            ProjectM.Terrain.ChunkSurface surface2 = lhs.Surface

		            System.Boolean boolean = UnityEngine.Object.op_Equality(surface2, surface) //(Object x, Object y)

		            if (boolean != False)
                        goto INSN_18180A0A5
                    endif
		        endif
                
		        ulong local8 = 0
		        return local8

		        INSN_18180A0A5:
		        ProjectM.Terrain.ChunkSurfaceBrush surfaceBrush = lhs.SurfaceBrush

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality()
		        return boolean2
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSurfaceAndBrush
	System.Boolean IsValid()
		ProjectM.Terrain.ChunkSurface surface = this.Surface
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(surface, local3) //(Object x, Object y)

		if (boolean == False)
		    return boolean
		endif
        
		ProjectM.Terrain.ChunkSurfaceBrush surfaceBrush = this.SurfaceBrush
		ulong local7 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(surfaceBrush, local7) //(Object x, Object y)
		return boolean2


