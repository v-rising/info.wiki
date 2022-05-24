Type: EntityAddUpdateRemoveEventSystem`2


	Generated Pseudocode:

	Declaring Type: ProjectM.EntityAddUpdateRemoveEventSystem`2
	System.Void OnCreate()

		Unity.Entities.EntityCommandBufferSystem local2 = this.GetBarrier()
		this._AddedQuery = local2
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType local4 = Unity.Entities.ComponentType.ReadOnly()
		local3[0] = local4

		Unity.Entities.ComponentType local5 = Unity.Entities.ComponentType.ReadOnly()
		local3[1] = local5

		Unity.Entities.ComponentType local6 = Unity.Entities.ComponentType.Exclude()
		local3[2] = local6

		Unity.Entities.EntityQuery local7 = .MakeEnabledQuery()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityAddUpdateRemoveEventSystem`2
	System.Void OnUpdate()
		ulong local1 = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityAddUpdateRemoveEventSystem`2
	Unity.Entities.EntityCommandBufferSystem GetBarrier()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityAddUpdateRemoveEventSystem`2
	System.Void .ctor()

		base..ctor()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityAddUpdateRemoveEventSystem`2
	System.Void OnCreateForCompiler()

		base..ctor()
		return
		throw new System.NullReferenceException()


