Type: <>c__DisplayClass_FadeOutUpperRoomParts


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem/ProjectM.Presentation.<>c__DisplayClass_FadeOutUpperRoomParts
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.LocalControlled& localCharacter, Unity.Transforms.Translation& translation)
		ulong local4 = 0
		ulong local5 = 0
		  = translation.

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = this.Item
		      = .
		      = .
		      = .

		    System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()

		    if (boolean2 != False)
                goto INSN_180AC6789
            endif
		endif
        

		System.Boolean boolean3 = ProjectM.CastleBuilding.RoomUtility.TryGetFloorAtTile()

		if (boolean3 == False)
            goto INSN_180AC6781
        endif

		ProjectM.CanFly item2 = this.Item
		System.Single _Value = item2.FlyingHeight._Value

		System.Boolean boolean4 = .TryGetSyncedEntity()

		if (boolean4 == False)
            goto INSN_180AC6781
        endif
		ulong local28 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean4 != False)
            goto INSN_180AC6781
        endif

		System.Boolean boolean5 = .HasComponent()

		if (boolean5 == False)
            goto INSN_180AC6781
        endif

		ProjectM.CastleBuilding.CastleRoom item3 = .Item
		ulong local32 = 0

		System.Boolean isEnclosedRoom = .IsEnclosedRoom

		if (isEnclosedRoom == False)
            goto INSN_180AC6781
        endif

		System.Boolean boolean6 = .HasComponent(local32) //(Entity entity)

		if (boolean6 == False)
            goto INSN_180AC6768
        endif

		ProjectM.CastleBuilding.CastleFloor item4 = .Item

		if (constant39 == 0)
            goto INSN_180AC6768
        endif

		..ctor()

		..ctor()

		ProjectM.CastleBuilding.RoomUtility.FindAllConnectedRoomsForFloor()

		Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray(local4) //(Allocator allocator)

		if (nativeArray <= 0)
            goto INSN_180AC6768
        endif
		System.Void* local47 = nativeArray.m_Buffer

		System.Boolean boolean7 = .HasComponent()

		if (boolean7 == False)
            goto INSN_180AC6752
        endif

		T item5 = .Item
		  = .
		  = .

		ProjectM.Presentation.FadeOutUpperRoomPartsSystem.SetFadeout()

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		System.Boolean boolean8 = .HasComponent(syncedEntityOrNull) //(Entity entity)

		if (boolean8 == False)
            goto INSN_180AC6752
        endif

		T item6 = .Item
		  = .
		  = .

		ProjectM.Presentation.FadeOutUpperRoomPartsSystem.SetFadeout()

		ProjectM.Presentation.FadeOutUpperRoomPartsSystem.SetFadeout()

		ProjectM.Presentation.FadeOutUpperRoomPartsSystem.SetFadeout()

		ProjectM.Presentation.FadeOutUpperRoomPartsSystem.SetFadeout()

		INSN_180AC6752:

		if (boolean8 != False)
            goto INSN_180AC6560
        endif

		INSN_180AC6768:

		INSN_180AC6781:

		INSN_180AC6789:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem/ProjectM.Presentation.<>c__DisplayClass_FadeOutUpperRoomParts
	System.Void ReadFromDisplayClass(ProjectM.Presentation.FadeOutUpperRoomPartsSystem/<>c__DisplayClass6_0& displayClass)
		  = displayClass.
		this.getCanFly = constant1
		ProjectM.Tiles.SpatialLookupParams spatialLookupParams = displayClass.spatialLookupParams
		this. = 
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = displayClass.spatialLookupParams.BoundsType
		this.spatialLookupParams = spatialLookupParams
		Unity.Entities.LookupCache m_Cache = displayClass.spatialLookupParams.BoundsType.m_Cache
		this.spatialLookupParams.BoundsType = boundsType
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = displayClass.spatialLookupParams.DestroyType
		this.spatialLookupParams.BoundsType.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.spatialLookupParams.DestroyType.m_Cache
		this.spatialLookupParams.DestroyType = destroyType
		Unity.Entities.LookupCache m_Cache3 = displayClass.getCastleFloor.m_Cache
		this.spatialLookupParams.DestroyType.m_Cache = m_Cache2
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor = displayClass.getCastleFloor
		this.getCastleFloor = getCastleFloor
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition = displayClass.getTilePosition
		this.getCastleFloor.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.getTilePosition.m_Cache
		this.getTilePosition = getTilePosition
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData = displayClass.getTileData
		this.getTilePosition.m_Cache = m_Cache4
		Unity.Entities.LookupCache m_Cache5 = displayClass.getTileData.m_Cache
		this.getTileData = getTileData
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoomConnection> getCastleRoomConnection = displayClass.getCastleRoomConnection
		this.getTileData.m_Cache = m_Cache5
		Unity.Entities.LookupCache m_Cache6 = displayClass.getCastleRoomConnection.m_Cache
		this.getCastleRoomConnection = getCastleRoomConnection
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoom> getCastleRoom = displayClass.getCastleRoom
		this.getCastleRoomConnection.m_Cache = m_Cache6
		Unity.Entities.LookupCache m_Cache7 = displayClass.getCastleRoom.m_Cache
		this.getCastleRoom = getCastleRoom
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloorRoof> getCastleFloorRoof = displayClass.getCastleFloorRoof
		this.getCastleRoom.m_Cache = m_Cache7
		Unity.Entities.LookupCache m_Cache8 = displayClass.getCastleFloorRoof.m_Cache
		this.getCastleFloorRoof = getCastleFloorRoof
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.CanFadeOut> getCanFadeOut = displayClass.getCanFadeOut
		this.getCastleFloorRoof.m_Cache = m_Cache8
		Unity.Entities.LookupCache m_Cache9 = displayClass.getCanFadeOut.m_Cache
		this.getCanFadeOut = getCanFadeOut
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoofOrnaments> getCastleRoofOrnaments = displayClass.getCastleRoofOrnaments
		this.getCanFadeOut.m_Cache = m_Cache9
		Unity.Entities.LookupCache m_Cache10 = displayClass.getCastleRoofOrnaments.m_Cache
		this.getCastleRoofOrnaments = getCastleRoofOrnaments
		this.getCastleRoofOrnaments.m_Cache = m_Cache10
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem/ProjectM.Presentation.<>c__DisplayClass_FadeOutUpperRoomParts
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Presentation.FadeOutUpperRoomPartsSystem/ProjectM.Presentation.<>c__DisplayClass_FadeOutUpperRoomParts/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem/ProjectM.Presentation.<>c__DisplayClass_FadeOutUpperRoomParts
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.FadeOutUpperRoomPartsSystem/ProjectM.Presentation.<>c__DisplayClass_FadeOutUpperRoomParts/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.LocalControlled localControlled = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem/ProjectM.Presentation.<>c__DisplayClass_FadeOutUpperRoomParts
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.FadeOutUpperRoomPartsSystem componentSystem, ProjectM.Presentation.FadeOutUpperRoomPartsSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(FadeOutUpperRoomPartsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return


