Type: RotateAroundAxisSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.RotateAroundAxisSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.RotateAroundAxis>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.LocalToWorld>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._Query = constant15
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateAroundAxisSystem
	System.Void OnUpdate()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.RotateAroundAxis> componentTypeHandle = .GetComponentTypeHandle<ProjectM.RotateAroundAxis>()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.LocalToWorld> componentTypeHandle2 = .GetComponentTypeHandle<Unity.Transforms.LocalToWorld>()

		Unity.Core.TimeData time = base.Time
		Unity.Entities.EntityQuery _Query = this._Query

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.RotateAroundAxisSystem/RotateJob>()

		base.set_Dependency()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateAroundAxisSystem
	static Unity.Mathematics.quaternion Rotation(Unity.Transforms.LocalToWorld localToWorld)

		Unity.Mathematics.float3 scale = MathExtensions.GetScale()
		System.Single single = scale.z
		  = .
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0

		if (local9 == 0)

		    if (local8 != 0)
		    endif
            
		endif
        
		ulong local10 = 0

		UnityEngine.Assertions.Assert.IsFalse(local7) //(Boolean condition)

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.mul()
		ulong local29 = 0
		localToWorld.Value = local29
		localToWorld. = local29

		localToWorld..ctor(local10) //(float4x4 m)
		return localToWorld



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateAroundAxisSystem
	static Unity.Mathematics.float3 GetScale(Unity.Mathematics.float4x4 matrix)
		ulong local1 = 0
		ulong local2 = 0
		matrix.c0 = local1
		matrix. = local2
		ulong local3 = 0
		matrix. = local3
		return matrix



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateAroundAxisSystem
	static Unity.Mathematics.float4x4 ScaleBy(Unity.Mathematics.float4x4 matrix, Unity.Mathematics.float3 scale)
		  = scale.
		  = scale.
		  = scale.

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.mul()
		Unity.Mathematics.float4 float4 = float4x4.c1
		matrix.c0 = constant22
		Unity.Mathematics.float4 float42 = float4x4.c2
		matrix.c1 = float4
		Unity.Mathematics.float4 float43 = float4x4.c3
		matrix.c2 = float42
		matrix.c3 = float43
		return matrix



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateAroundAxisSystem
	static Unity.Mathematics.float3 Invert(Unity.Mathematics.float3 f)
		  = .
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		if (local5 == 0)

		    if (local4 != 0)
		    endif
            
		endif
        

		UnityEngine.Assertions.Assert.IsFalse(local3) //(Boolean condition)
		f.x = constant20
		f.y = constant20
		f.z = constant20
		return f



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateAroundAxisSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateAroundAxisSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


