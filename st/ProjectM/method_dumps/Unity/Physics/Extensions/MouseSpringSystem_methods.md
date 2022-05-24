Type: MouseSpringSystem


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MouseSpringSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		Unity.Physics.Extensions.MousePickSystem orCreateSystem = world.GetOrCreateSystem<Unity.Physics.Extensions.MousePickSystem>()
		this.m_PickSystem = orCreateSystem
		Unity.Entities.EntityQueryDesc[] local4 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MousePick' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local7[0] = componentType
		entityQueryDesc.All = local7

		if (componentType != 0)
		    local4[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    this.m_MouseGroup = constant37
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MouseSpringSystem
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local2 = 0

		System.Int32 local3 = .CalculateEntityCount()

		if (local3 != 0)
		    System.Int64 local4 = 1

		    Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> local5 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		    System.Int64 local6 = 1
		    Unity.Entities.LookupCache local7 = local5.m_Cache

		    Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> local8 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		    ulong local9 = 0
		    Unity.Entities.LookupCache local10 = local8.m_Cache

		    Unity.Entities.ComponentDataFromEntity`1<Unity.Physics.PhysicsVelocity> local11 = .GetComponentDataFromEntity<Unity.Physics.PhysicsVelocity>()
		    System.Int64 local12 = 1
		    Unity.Entities.LookupCache local13 = local11.m_Cache

		    Unity.Entities.ComponentDataFromEntity`1<Unity.Physics.PhysicsMass> local14 = .GetComponentDataFromEntity<Unity.Physics.PhysicsMass>()
		    Unity.Physics.Extensions.MousePickSystem local15 = this.m_PickSystem
		    Unity.Entities.LookupCache local16 = local14.m_Cache

		    if ( != 0)
		        ulong local17 = 0

		        Unity.Jobs.JobHandle local18 = local15.Dependency
		        Unity.Physics.Extensions.MousePickSystem local19 = this.m_PickSystem

		        T local20 = local15.Value
		        ulong local21 = 0

		        [instruction error - managed method being called is null]
		        ulong local23 = 0

		        .Complete()
		        Unity.Physics.Extensions.MousePickSystem local24 = this.m_PickSystem
		    endif
            
		    Unity.Collections.NativeArray`1<Unity.Physics.Extensions.MousePickSystem/SpringData> local25 = local15.SpringDatas



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MouseSpringSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MouseSpringSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


