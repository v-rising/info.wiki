Type: EntityUpdateEventSystem`2


	Generated Pseudocode:

	Declaring Type: ProjectM.EntityUpdateEventSystem`2
	System.Void OnCreate()

		Unity.Entities.EntityCommandBufferSystem local2 = this.GetBarrier()
		this._UpdatedQuery = local2
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType local4 = Unity.Entities.ComponentType.ReadOnly()
		local3[0] = local4

		Unity.Entities.ComponentType local5 = Unity.Entities.ComponentType.ReadOnly()
		local3[1] = local5

		Unity.Entities.ComponentType local6 = Unity.Entities.ComponentType.ReadWrite()
		local3[2] = local6

		Unity.Entities.EntityQuery local7 = .MakeEnabledQuery()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityUpdateEventSystem`2
	System.Void OnUpdate()
		Unity.Entities.EntityQuery local1 = this._UpdatedQuery
		ulong local2 = 0
		ulong local3 = 0

		if (local1 != 0)

		    Unity.Entities.EntityCommandBuffer local4 = .CreateCommandBuffer()
		else

		    ..ctor(3) //(Allocator label)
		endif
        
		ulong local6 = 0

		Unity.Entities.EntityCommandBuffer/ParallelWriter local7 = .AsParallelWriter()
		ulong local8 = 0

		Unity.Entities.World local9 = base.World
		ulong local10 = 0

		System.Boolean local11 = ProjectM.WorldUtility.IsServerWorld(local9) //(World world)
		ulong local12 = 0

		Unity.Entities.EntityTypeHandle local13 = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<T> local14 = .GetComponentTypeHandle()
		ulong local15 = 0

		Unity.Entities.ComponentTypeHandle`1<T> local17 = .GetComponentTypeHandle()
		ulong local18 = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityUpdateEventSystem`2
	Unity.Entities.EntityCommandBufferSystem GetBarrier()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityUpdateEventSystem`2
	System.Void .ctor()

		base..ctor()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityUpdateEventSystem`2
	System.Void OnCreateForCompiler()

		base..ctor()
		return
		throw new System.NullReferenceException()


