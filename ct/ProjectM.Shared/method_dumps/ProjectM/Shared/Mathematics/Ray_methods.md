Type: Ray


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Ray
	System.Void .ctor(Unity.Mathematics.float3 position, Unity.Mathematics.float3 direction)
		System.Single single = position.z
		this.Position.z = single
		System.Single single2 = direction.z
		this. = single2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Ray
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local4 = obj
		          = this.
		          = this.
		        return True
		    endif
            
		    ulong local7 = 0
		    return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Ray
	System.Boolean Equals(ProjectM.Shared.Mathematics.Ray other)
		  = this.
		  = this.
		return True
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Ray
	System.Int32 GetHashCode()
		System.Single single = this.Position.z
		System.Int64 local2 =  * 0x86068063
		System.Int64 local3 = this * 0x9B13B92D
		local2 += 3612677113
		ProjectM.Shared.Mathematics.Ray local4 = this * single
		  = this.
		System.Int64 local5 = local4 * 0x9B13B92D
		ProjectM.Shared.Mathematics.Ray local6 = local4 * single
		System.Int64 local7 =  * 0x86068063
		local6 += local7
		local7 += local6
		local6 += local2
		local6 += local3
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Ray
	System.Boolean Intersects(ProjectM.Shared.Mathematics.Plane plane, System.Single& distance)
		  = this.
		  =  * .
		System.Single single = this.Position.z
		ulong local6 = 0
		  =  * .
		distance.m_value = constant11

		if (local6 > constant11)
		endif
        
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Ray
	Unity.Mathematics.float3 GetPoint(System.Single distance)
		this. = local2
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Ray
	static System.Boolean op_Inequality(ProjectM.Shared.Mathematics.Ray a, ProjectM.Shared.Mathematics.Ray b)
		  = a.
		  = a.
		ulong local6 = 0
		return local6
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Ray
	static System.Boolean op_Equality(ProjectM.Shared.Mathematics.Ray a, ProjectM.Shared.Mathematics.Ray b)
		  = a.
		  = a.
		return True
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Ray
	System.String ToString()

		System.String string = System.String.Format("{{Position:{0} Direction:{1}}}", "{{Position:{0} Direction:{1}}}", "{{Position:{0} Direction:{1}}}") //(String format, Object arg0, Object arg1)
		return string


