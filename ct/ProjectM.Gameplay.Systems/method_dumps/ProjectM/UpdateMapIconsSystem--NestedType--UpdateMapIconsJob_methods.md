Type: UpdateMapIconsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateMapIconsSystem/UpdateMapIconsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local5 = 0

		System.Boolean boolean = .ExecuteChunk(chunkIndex) //(Int32 chunkIndex)

		if (boolean != False)

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.MapIconData> mapIconDataType = this.MapIconDataType

		    Unity.Collections.NativeArray`1<ProjectM.MapIconData> nativeArray2 = .GetNativeArray<ProjectM.MapIconData>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.MapIconTargetEntity> mapIconTargetEntityType = this.MapIconTargetEntityType

		    Unity.Collections.NativeArray`1<ProjectM.MapIconTargetEntity> nativeArray3 = .GetNativeArray<ProjectM.MapIconTargetEntity>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.MapIconPosition> mapIconPositionType = this.MapIconPositionType

		    Unity.Collections.NativeArray`1<ProjectM.MapIconPosition> nativeArray4 = .GetNativeArray<ProjectM.MapIconPosition>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.TeamBoundMapIcon> teamBoundMapIconType = this.TeamBoundMapIconType

		    Unity.Collections.NativeArray`1<ProjectM.TeamBoundMapIcon> nativeArray5 = .GetNativeArray<ProjectM.TeamBoundMapIcon>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.VBloodBoundMapIcon> vBloodBoundMapIconType = this.VBloodBoundMapIconType

		    Unity.Collections.NativeArray`1<ProjectM.VBloodBoundMapIcon> nativeArray6 = .GetNativeArray<ProjectM.VBloodBoundMapIcon>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.WaypointMapIcon> waypointMapIconType = this.WaypointMapIconType

		    Unity.Collections.NativeArray`1<ProjectM.WaypointMapIcon> nativeArray7 = .GetNativeArray<ProjectM.WaypointMapIcon>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.TeamBoundMapIcon> teamBoundMapIconType2 = this.TeamBoundMapIconType

		    System.Boolean boolean2 = chunk.Has<ProjectM.TeamBoundMapIcon>(teamBoundMapIconType2) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.VBloodBoundMapIcon> vBloodBoundMapIconType2 = this.VBloodBoundMapIconType

		    System.Boolean boolean3 = chunk.Has<ProjectM.VBloodBoundMapIcon>(vBloodBoundMapIconType2) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.WaypointMapIcon> waypointMapIconType2 = this.WaypointMapIconType

		    System.Boolean boolean4 = chunk.Has<ProjectM.WaypointMapIcon>(waypointMapIconType2) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		    if (constant56 > 0)
		         -= boolean4
		         -= 

		        System.Boolean boolean5 = .HasComponent()

		        if (boolean5 != False)

		            ProjectM.Controller item = .Item

		            System.Boolean boolean6 = .TryGetSyncedEntity()

		            if (boolean6 != False)

		                System.Boolean boolean7 = .HasComponent()

		                if (boolean7 != False)

		                    T item2 = .Item
		                      = .

		                    T item3 = .Item
		                      = .

		                    System.Boolean isTeamAllowed = ProjectM.MapIconUtilities.IsTeamAllowed()

		                    if (isTeamAllowed == False)
		                        EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer

		                        ProjectM.Shared.DestroyUtility.Destroy()

		                        ProjectM.UpdateMapIconsSystem.ResetMapIconUserData()
		                    else

		                        if ( != local5)

		                            T item4 = .Item
		                              = .

		                            Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		                            Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		                            System.Int32 length = .Length

		                            if (length > 0)

		                                ProjectM.UnlockedProgressionElement item6 = .Item
		                                Unity.Entities.Chunk* local48 = chunk.m_Chunk
		                                ProjectM.PrefabGUID local49 = item6.UnlockedPrefab

		                                [instruction error - managed method being called is null]

		                                if (item6 != 0)
                                            goto INSN_181A26A12
                                        endif
		                                local5 += 1

		                                System.Int32 length2 = local49.Length
		                            endif
                                    
		                        endif
                                

		                        if ( == local5)
                                    goto INSN_181A268DD
                                endif

		                        System.Boolean boolean8 = .TryGetValue()

		                        if (boolean8 == False)
                                    goto INSN_181A26A62
                                endif
		                          = this.

		                        System.Boolean isWaypointUnlocked = ProjectM.WaypointUtility.IsWaypointUnlocked()

		                        INSN_181A268DD:

		                        System.Boolean boolean9 = .HasComponent()

		                        if (boolean4 == False)
                                    goto INSN_181A26A90
                                endif

		                        [instruction error - managed method being called is null]

		                        if (boolean9 == False)
                                    goto INSN_181A26A85
                                endif

		                        T item7 = boolean4.Item
		                          = .

		                        T item8 = boolean4.Item
		                          = .

		                        System.Boolean isDiscoverable = ProjectM.MapIconUtilities.IsDiscoverable()

		                        System.Boolean boolean10 = .HasComponent()
		                        System.Boolean local66 = boolean10 == False

		                        if (local66 == False)
                                    goto INSN_181A26A09
                                endif

		                        T item9 = boolean10.Item
		                          = .

		                        System.Boolean isDiscoverable2 = ProjectM.MapIconUtilities.IsDiscoverable()

		                        INSN_181A26A09:

		                        if (local66 == False)
                                    goto INSN_181A26A85
                                endif

		                        if (isDiscoverable2 != False)
                                    goto INSN_181A26A85
                                endif

		                        INSN_181A26A12:

		                        ProjectM.Shared.DestroyUtility.Destroy()

		                        ProjectM.UpdateMapIconsSystem.ResetMapIconUserData()

		                        INSN_181A26A62:

		                        ProjectM.Shared.DestroyUtility.Destroy()

		                        INSN_181A26A85:

		                        INSN_181A26A90:

		                        if (constant117 != 0)
                                    goto INSN_181A26AEC
                                endif

		                        System.Boolean boolean11 = .HasComponent()

		                        if (boolean11 != False)
                                    goto INSN_181A26BD6
                                endif

		                        if (isDiscoverable != False)
                                    goto INSN_181A26AC9
                                endif

		                        if (boolean11 == False)
                                    goto INSN_181A26BD6
                                endif

		                        INSN_181A26AC9:

		                        ProjectM.Shared.DestroyUtility.Destroy()

		                        INSN_181A26AEC:

		                        if (isDiscoverable != False)
                                    goto INSN_181A26AFC
                                endif

		                        if (chunkIndex == 0)
                                    goto INSN_181A26B72
                                endif

		                        INSN_181A26AFC:

		                        T item10 = .Item
		                          = .

		                        Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		                        .set_Item()

		                        if (isDiscoverable != False)
                                    goto INSN_181A26B7A
                                endif

		                        INSN_181A26B72:

		                        if (chunkIndex == 0)
                                    goto INSN_181A26BD6
                                endif

		                        INSN_181A26B7A:

		                        System.Boolean boolean12 = .HasComponent()

		                        if (boolean12 == False)
                                    goto INSN_181A26BD6
                                endif

		                        T item11 = .Item

		                        .set_Item()

		                        INSN_181A26BD6:
		                    endif
                            
		                     += 4
		                     += 20
		                     += 56
		                     += 12

		                    if (boolean12 == False)
		                    endif
                            
		                endif
                        
		                return


