Type: Plane


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Void .ctor(Unity.Mathematics.float4 value)
		System.Single single = value.z
		System.Single single2 = value.w
		this.Distance = single2
		this.Normal.z = single

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single3 = float3.z
		this.Normal.z = single3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Void .ctor(Unity.Mathematics.float3 normal, System.Single d)
		System.Single single = normal.z
		this.Distance = d
		  = single * .
		this.Normal.z = single

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single2 = float3.z
		this.Normal.z = single2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Void .ctor(Unity.Mathematics.float3 a, Unity.Mathematics.float3 b, Unity.Mathematics.float3 c)

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single = float3.z
		this.Normal.z = single
		System.Single single2 = a.z
		  =  * .
		  =  * .
		this.Distance = 

		Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalize()
		System.Single single3 = float32.z
		this.Normal.z = single3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Void .ctor(System.Single a, System.Single b, System.Single c, System.Single d)
		this.Normal.z = c
		this.Distance = 0

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single = float3.z
		this.Normal.z = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Double Dot(Unity.Mathematics.float4 value)
		System.Single single = value.y
		Unity.Mathematics.float3 local3 =  * this.Normal
		System.Single local4 = single * this.Normal.y
		System.Single single2 = value.z
		System.Single local6 = single2 * this.Normal.z
		System.Single single3 = value.w
		System.Single local8 = single3 * this.Distance
		ulong local9 = 0
		return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Void Dot(Unity.Mathematics.float4& value, System.Single& result)
		Unity.Mathematics.float3 normal = this.Normal
		System.Single local4 = normal * value.x
		System.Single single = this.Normal.y
		System.Single local6 = single * value.y
		System.Single single2 = this.Normal.z
		System.Single local8 = single2 * value.z
		System.Single single3 = value.w
		System.Single local10 = single3 * this.Distance
		result.m_value = local6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Double DotCoordinate(Unity.Mathematics.float3 value)
		System.Single single = value.z
		Unity.Mathematics.float3 local3 =  * this.Normal
		System.Single local4 = single * this.Normal.z
		System.Single local5 =  * this.Normal.y
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Void DotCoordinate(Unity.Mathematics.float3& value, System.Single& result)
		System.Single single = this.Normal.y
		System.Single local4 = single * value.y
		Unity.Mathematics.float3 normal = this.Normal
		System.Single local6 = normal * value.x
		System.Single single2 = this.Normal.z
		System.Single local8 = single2 * value.z
		result.m_value = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Double DotNormal(Unity.Mathematics.float3 value)
		System.Single single = value.z
		Unity.Mathematics.float3 local3 =  * this.Normal
		System.Single local4 = single * this.Normal.z
		System.Single local5 =  * this.Normal.y
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Void DotNormal(Unity.Mathematics.float3& value, System.Single& result)
		System.Single single = this.Normal.y
		System.Single local4 = single * value.y
		Unity.Mathematics.float3 normal = this.Normal
		System.Single local6 = normal * value.x
		System.Single single2 = this.Normal.z
		System.Single local8 = single2 * value.z
		result.m_value = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Void Normalize()
		System.Single single = this.Normal.z

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single2 = float3.z
		this.Normal.z = single2
		ulong local8 = 0
		System.Single local10 = local8 * this.Distance
		this.Distance = local10
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	static ProjectM.Shared.Mathematics.Plane Normalize(ProjectM.Shared.Mathematics.Plane value)

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single = float3.z
		ulong local5 = 0
		  = local5 * .
		value.Distance = local5
		return value



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	static System.Void Normalize(ProjectM.Shared.Mathematics.Plane& value, ProjectM.Shared.Mathematics.Plane& result)
		System.Single single = value.Normal.z

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single2 = float3.z
		result.Normal.z = single2
		ulong local12 = 0
		System.Single local14 = local12 * value.Distance
		result.Distance = local14
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	static System.Boolean op_Inequality(ProjectM.Shared.Mathematics.Plane plane1, ProjectM.Shared.Mathematics.Plane plane2)
		ulong local6 = 0
		return local6
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	static System.Boolean op_Equality(ProjectM.Shared.Mathematics.Plane plane1, ProjectM.Shared.Mathematics.Plane plane2)
		return True
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Boolean Equals(System.Object other)

		if (other != 0)

		    if (other != 0)
		        local4 = other
		        return True
		    endif
            
		    ulong local7 = 0
		    return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Boolean Equals(ProjectM.Shared.Mathematics.Plane other)
		return True
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Int32 GetHashCode()
		System.Single single = this.Normal.z
		System.Int64 local3 =  * 0x86068063
		System.Int64 local5 = constant2 * 0x9B13B92D

		System.Int32 hashCode = this.GetHashCode()
		  = local4 * local7
		local4 += local3
		local7 += local4
		return hashCode



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.String ToString()
		System.Single single = this.Normal.z

		System.String string = System.String.Format("{{Normal:{0} D:{1}}}", single, single) //(String format, Object arg0, Object arg1)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	static ProjectM.Shared.Mathematics.Plane FromNormalAndPosition(Unity.Mathematics.float3 normal, Unity.Mathematics.float3 pointOnPlane)
		System.Single single = pointOnPlane.z
		  =  * .
		normal. = single
		normal.x = 
		  = single * .

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single2 = float3.z
		normal. = single2
		return normal



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.Plane
	System.Boolean Raycast(ProjectM.Shared.Mathematics.Ray ray, System.Single& enter)

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single = float3.z
		ray. = single
		System.Single single2 = this.Normal.z

		Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalize()
		System.Single single3 = this.Normal.z
		  =  * .
		System.Single single4 = ray.Position.z
		  = single4 * .
		ulong local13 = 0

		if (local13 == 0)
		    ulong local14 = 0

		    if (constant9 <= local14)

		        if (local14 > constant9)
		            enter.m_value = constant10
		        else
		            enter.m_value = constant10
		        else
		        endif
                
		        ulong local15 = 0
		    endif
            
		    return local15


