Type: BeforeTileModelUpdate


	Generated Pseudocode:

	Declaring Type: ProjectM.BeforeTileModelUpdate
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UpdateTilePositionSystem existingSystem = world.GetExistingSystem<ProjectM.UpdateTilePositionSystem>()
		this._UpdateLastTilePositionSystem = existingSystem
		Unity.Entities.EntityQueryDesc[] local4 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		entityQueryDesc.Options = 10
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileModelRegistrationState>()
		local7[0] = componentType
		entityQueryDesc.All = local7
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local9[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.DisabledTileModel>()
		local9[1] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DisabledDueToTimeout>()
		local9[2] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledWaitingForTransform>()
		local9[3] = componentType5
		entityQueryDesc.None = local9

		if (componentType5 != 0)
		    local4[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    ulong local15 = 0
		    this._ToRegisterQuery = constant45

		    .SetSharedComponentFilter<ProjectM.TileModelRegistrationState>(local15) //(SharedComponent1 sharedComponent1)
		    Unity.Entities.EntityQueryDesc[] local16 = new Unity.Entities.EntityQueryDesc[1]
		    Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		    entityQueryDesc2..ctor()
		    entityQueryDesc2.Options = 26
		    Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileModelRegistrationState>()
		    local19[0] = componentType6
		    entityQueryDesc2.All = local19
		    Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[4]

		    Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		    local21[0] = componentType7

		    Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.DisabledTileModel>()
		    local21[1] = componentType8

		    Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DisabledDueToTimeout>()
		    local21[2] = componentType9

		    Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledWaitingForTransform>()
		    local21[3] = componentType10
		    entityQueryDesc2.Any = local21

		    if (componentType10 == 0)
                goto INSN_180F9615F
            endif
		    local16[0] = entityQueryDesc2

		    [instruction error - managed method being called is null]
		    this._ToUnregisterQuery = constant77

		    .SetSharedComponentFilter<ProjectM.TileModelRegistrationState>()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BeforeTileModelUpdate
	System.Void OnUpdate()
		ProjectM.UpdateTilePositionSystem _UpdateLastTilePositionSystem = this._UpdateLastTilePositionSystem
		ulong local2 = 0
		Unity.Jobs.JobHandle _WriterHandle = _UpdateLastTilePositionSystem._WriterHandle
		Unity.Collections.NativeQueue`1<ProjectM.ManualTileModelUpdate> _ManualDirtyEvents = _UpdateLastTilePositionSystem._ManualDirtyEvents

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()
		Unity.Entities.EntityQuery _ToRegisterQuery = this._ToRegisterQuery

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.BeforeTileModelUpdate/AddPrefabsJob>()

		base.set_Dependency()

		Unity.Entities.EntityTypeHandle entityTypeHandle2 = base.GetEntityTypeHandle()
		Unity.Entities.EntityQuery _ToUnregisterQuery = this._ToUnregisterQuery

		Unity.Jobs.JobHandle dependency3 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.BeforeTileModelUpdate/AddPrefabsJob>()

		base.set_Dependency()
		ProjectM.UpdateTilePositionSystem _UpdateLastTilePositionSystem2 = this._UpdateLastTilePositionSystem

		Unity.Jobs.JobHandle dependency4 = .Dependency
		Unity.Jobs.JobHandle _WriterHandle2 = _UpdateLastTilePositionSystem2._WriterHandle

		[instruction error - managed method being called is null]
		_UpdateLastTilePositionSystem2._WriterHandle = constant41
		Unity.Jobs.JobHandle _ReaderHandle = _UpdateLastTilePositionSystem2._ReaderHandle

		[instruction error - managed method being called is null]
		_UpdateLastTilePositionSystem2._ReaderHandle = constant45
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BeforeTileModelUpdate
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BeforeTileModelUpdate
	System.Void OnCreateForCompiler()

		base..ctor()
		return


