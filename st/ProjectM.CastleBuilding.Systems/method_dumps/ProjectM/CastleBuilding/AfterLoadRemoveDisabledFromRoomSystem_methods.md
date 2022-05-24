Type: AfterLoadRemoveDisabledFromRoomSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.AfterLoadRemoveDisabledFromRoomSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/LoadedTag>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleRoof>()
		local1[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisableWhenNoPlayersInRange>()
		local1[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledDueToNoPlayersInRange>()
		local1[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local1[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WasDisabledBeforeNoPlayersInRange>()
		local1[5] = componentType6

		[instruction error - managed method being called is null]
		this._Query = constant27

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.AfterLoadRemoveDisabledFromRoomSystem
	System.Void OnUpdate()

		System.Int32 int32 = .CalculateEntityCount()

		System.String string = System.String.Format("Repaired {0} roofs with WasDisabledBeforeNoPlayersInRange", local3) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'WasDisabledBeforeNoPlayersInRange' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Disabled' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'DisabledDueToNoPlayersInRange' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		ulong local22 = 0

		local22..ctor(componentType, componentType2, componentType3) //(ComponentType a, ComponentType b, ComponentType c)

		local22.RemoveComponent()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.AfterLoadRemoveDisabledFromRoomSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.AfterLoadRemoveDisabledFromRoomSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


