Type: TileModelSetRegisteredState


	Generated Pseudocode:

	Declaring Type: ProjectM.TileModelSetRegisteredState
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		entityQueryDesc.Options = 10
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileModelRegistrationState>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local6[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.DisabledTileModel>()
		local6[1] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DisabledDueToTimeout>()
		local6[2] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledWaitingForTransform>()
		local6[3] = componentType5
		entityQueryDesc.None = local6

		if (componentType5 != 0)
		    local1[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    ulong local12 = 0
		    this._ToRegisterQuery = constant42

		    .SetSharedComponentFilter<ProjectM.TileModelRegistrationState>(local12) //(SharedComponent1 sharedComponent1)
		    Unity.Entities.EntityQueryDesc[] local13 = new Unity.Entities.EntityQueryDesc[1]
		    Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		    entityQueryDesc2..ctor()
		    entityQueryDesc2.Options = 26
		    Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileModelRegistrationState>()
		    local16[0] = componentType6
		    entityQueryDesc2.All = local16
		    Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[4]

		    Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		    local18[0] = componentType7

		    Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.DisabledTileModel>()
		    local18[1] = componentType8

		    Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DisabledDueToTimeout>()
		    local18[2] = componentType9

		    Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledWaitingForTransform>()
		    local18[3] = componentType10
		    entityQueryDesc2.Any = local18

		    if (componentType10 == 0)
                goto INSN_18279FC4F
            endif
		    local13[0] = entityQueryDesc2

		    [instruction error - managed method being called is null]
		    this._ToUnregisterQuery = constant74

		    .SetSharedComponentFilter<ProjectM.TileModelRegistrationState>()
		    Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CustomDirtyTileBoundsEvent>()
		    local24[0] = componentType11

		    [instruction error - managed method being called is null]
		    this._CustomDirtyEventQuery = constant84
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TileModelSetRegisteredState
	System.Void OnDestroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.TileModelSetRegisteredState
	System.Void OnUpdate()

		System.Boolean isEmpty = .IsEmpty

		System.Boolean isEmpty2 = .IsEmpty
		System.Boolean local6 = isEmpty2 == False

		if (isEmpty == False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.EntityQuery _ToRegisterQuery = this._ToRegisterQuery

		    .SetSharedComponentData<ProjectM.TileModelRegistrationState>()
		endif
        

		if (local6 == False)
            goto INSN_18279FD44
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.EntityQuery _ToUnregisterQuery = this._ToUnregisterQuery
		ulong local13 = 0

		.SetSharedComponentData<ProjectM.TileModelRegistrationState>(_ToUnregisterQuery, local13) //(EntityQuery query, T componentData)

		INSN_18279FD44:

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
            goto INSN_18279FD7D
        endif

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		Unity.Entities.EntityQuery _CustomDirtyEventQuery = this._CustomDirtyEventQuery

		.DestroyEntity(_CustomDirtyEventQuery) //(EntityQuery entityQuery)

		INSN_18279FD7D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TileModelSetRegisteredState
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TileModelSetRegisteredState
	System.Void OnCreateForCompiler()

		base..ctor()
		return


