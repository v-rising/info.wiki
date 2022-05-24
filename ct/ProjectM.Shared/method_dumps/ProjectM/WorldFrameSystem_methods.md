Type: WorldFrameSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.WorldFrameSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'WorldFrame' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local3) //(ComponentType[] types)
		this._WorldFrameSingleton = entity

		base.RequireSingletonForUpdate<ProjectM.WorldFrame>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldFrameSystem
	System.Void OnUpdate()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _WorldFrameSingleton = this._WorldFrameSingleton

		ProjectM.WorldFrame componentData = .GetComponentData<ProjectM.WorldFrame>(_WorldFrameSingleton) //(Entity entity)
		System.Int32 local7 = componentData.Frame

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		System.Int32 local9 = local7 + 1

		.SetComponentData<ProjectM.WorldFrame>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldFrameSystem
	System.String get_PersistentIdentifier()
		return "WorldFrame"



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldFrameSystem
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)
		ulong local2 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _WorldFrameSingleton = this._WorldFrameSingleton

		System.Boolean boolean = .HasComponent<ProjectM.WorldFrame>(_WorldFrameSingleton) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.Entity _WorldFrameSingleton2 = this._WorldFrameSingleton

		    ProjectM.WorldFrame componentData = .GetComponentData<ProjectM.WorldFrame>(_WorldFrameSingleton2) //(Entity entity)
		    System.Int32 local11 = componentData.Frame
		endif
        

		netBuffer.Write(local2) //(Int32 source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldFrameSystem
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _WorldFrameSingleton = this._WorldFrameSingleton

		ProjectM.WorldFrame componentData = .GetComponentData<ProjectM.WorldFrame>(_WorldFrameSingleton) //(Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.SetComponentData<ProjectM.WorldFrame>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldFrameSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldFrameSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


