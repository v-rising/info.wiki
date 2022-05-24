Type: HandleRoomEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleRoomEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.CastleRoomEvent> nativeArray = .GetNativeArray<ProjectM.CastleBuilding.CastleRoomEvent>()
		ulong local7 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    this.HandleRoomEvent()
		    local7 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleRoomEventsJob
	System.Void HandleRoomEvent(ProjectM.CastleBuilding.CastleRoomEvent& roomEvent)
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer item2 = .Item

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 != False)

		            .AddComponent<ProjectM.Shared.CastleWorkstationRecalculateLevel>()

		            T item3 = .Item

		            T item4 = .Item
		            ulong local12 = 0
		              = .

		            [instruction error - managed method being called is null]

		            System.Boolean boolean3 = ProjectM.CastleBuilding.RoomUtility.TryGetFloorAtTile()

		            if (boolean3 != False)
		                ulong local26 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (boolean3 != False)

		                    T item5 = local3.Item
		                      = .
		                endif
                        
		                ulong local29 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (boolean3 == False)
                            goto INSN_1849600C1
                        endif

		                System.Int32 int32 = Unity.Collections.NativeArrayExtensions.IndexOf<Unity.Entities.Entity, Unity.Entities.Entity>()

		                if (int32 == -1)
                            goto INSN_1849600C1
                        endif

		                .RemoveAtSwapBack(int32) //(Int32 index)

		                INSN_1849600C1:
		                ulong local33 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (int32 == 0)
                            goto INSN_1849600F2
                        endif

		                .Add()

		                INSN_1849600F2:

		                [instruction error - managed method being called is null]

		                if (int32 != 0)
                            goto INSN_184960454
                        endif

		                [instruction error - managed method being called is null]
		                ulong local37 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (int32 != 0)
                            goto INSN_18496019A
                        endif

		                if (int32 == 0)
                            goto INSN_184960454
                        endif

		                [instruction error - managed method being called is null]
		                  = int32.

		                .set_Item()

		                INSN_18496019A:

		                if (int32 != 0)
                            goto INSN_184960251
                        endif

		                [instruction error - managed method being called is null]
		                  = int32.

		                .set_Item()

		                .RemoveAt(local3) //(Int32 index)

		                Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		                System.Boolean boolean4 = ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem.AddWorkstationEntity()

		                INSN_184960251:
		                ulong local44 = 0

		                .SetComponent<ProjectM.CastleBuilding.CastleRoomConnection>()

		                .RemoveAt(local3) //(Int32 index)
		            else
		                System.Object[] local46 = new System.Object[5]
		                local46[0] = item2
		                local46[1] = item2
		                local46[2] = local47
		                local46[3] = constant101

		                System.Int32 length2 = .Length
		                local46[4] = length2

		                System.String string = System.String.Format("CastleBuildingWorkstations - HandleRoomEvent - WorkstationEntity {0} does not exist! roomEvent.EventType: {1}, roomEvent.Merged: {2}, roomEvent.RoomEntity: {3}, roomWorkstationsBuffer.Length: {4}", local46) //(String format, Object[] args)

		                UnityEngine.Debug.LogError(string) //(Object message)
		            endif
                    
		            local3 += 1

		            System.Int32 length3 = .Length
		        endif
                
		        return
		    endif
            

		    System.String string2 = System.String.Format("CastleBuildingWorkstations - HandleRoomEvent - RoomEntity {0} from castleEventType {1} does not exist or is missing CastleRoomWorkstationsBuffer!", boolean, boolean) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    return
		    throw new System.IndexOutOfRangeException()


