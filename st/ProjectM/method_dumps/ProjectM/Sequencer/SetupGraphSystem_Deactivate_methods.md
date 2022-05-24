Type: SetupGraphSystem_Deactivate


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SetupGraphSystem_Deactivate
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'RunSetupGraphTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant18
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SetupGraphSystem_Deactivate
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.RemoveComponent<ProjectM.Sequencer.RunSetupGraphTag>()
		throw new System.MissingMethodException()

		if (constant12 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SetupGraphSystem_Deactivate
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SetupGraphSystem_Deactivate
	System.Void OnCreateForCompiler()

		base..ctor()
		return


