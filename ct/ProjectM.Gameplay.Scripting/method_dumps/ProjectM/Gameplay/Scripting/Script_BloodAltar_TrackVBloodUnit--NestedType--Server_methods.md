Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		    if (local2 != 0)

		        game.SetComponentImmediate<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		        if (local2 != 0)

		            game.SetComponentImmediate<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		            if (local2 != 0)

		                if (Math != 0)
		                    ulong local4 = 0

		                    if (local2 > local4)

		                        game.Destroy()
		                    else

		                        if (local2 <= local4)
		                            System.Int64 local7 = 1
		                            Unity.Entities.EntityQueryDesc[] local8 = new Unity.Entities.EntityQueryDesc[1]
		                            Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		                            entityQueryDesc..ctor()
		                            System.Int64 local11 = 2
		                            Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[2]

		                            Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodUnitSpawnSource>()
		                            local12[0] = componentType

		                            Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitCompositionGroupUnitEntry>()
		                            local12[1] = componentType2
		                            entityQueryDesc.All = local12
		                            entityQueryDesc.Options = 2

		                            if (componentType2 == 0)
                                        goto INSN_18251C9D8
                                    endif
		                            local8[0] = entityQueryDesc

		                            Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		                            ulong local18 = 0
		                            System.Int32 2 = 2

		                            Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		                            Unity.Collections.NativeArray`1<ProjectM.VBloodUnitSpawnSource> nativeArray2 = .ToComponentDataArray<ProjectM.VBloodUnitSpawnSource>()

		                            if (nativeArray2 > 0)
		                                System.Void* local24 = nativeArray2.m_Buffer

		                                game.SetComponentImmediate<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		                                if (nativeArray2 != 0)
		                                    ulong local25 = 0

		                                    System.Int32 length = game.Length

		                                    if (length > 0)

		                                        T item = game.Item

		                                        game.SetComponentImmediate<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		                                        if (item != 0)

		                                            [instruction error - managed method being called is null]

		                                            if (item != 0)

		                                                T item2 = game.Item

		                                                game.SetComponentImmediate<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>(local2, local2) //(Entity entity, T component)

		                                                if (item2 != 0)
		                                                endif
                                                        
		                                                local25 += 1

		                                                System.Int32 length2 = game.Length
		                                            endif
                                                    
		                                        endif
                                                

		                                        game.SetComponentImmediate<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		                                        if (nativeArray2 == 0)
                                                    goto INSN_18251C7C7
                                                endif

		                                        if (local18 != 0)
                                                    goto INSN_18251C874
                                                endif
		                                        ulong local32 = 0

		                                        System.Int32 length3 = game.Length

		                                        if (length3 <= 0)
                                                    goto INSN_18251C7D0
                                                endif

		                                        T item3 = .Item

		                                        [instruction error - managed method being called is null]

		                                        if (item3 == 0)
                                                    goto INSN_18251C7AB
                                                endif

		                                        game.SetComponentImmediate<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		                                        if (item3 == 0)
                                                    goto INSN_18251C7AB
                                                endif
		                                        System.Int64 local36 = 1

		                                        INSN_18251C7AB:
		                                        local32 += 1

		                                        System.Int32 length4 = game.Length

		                                        INSN_18251C7C7:

		                                        if (local18 != 0)
                                                    goto INSN_18251C874
                                                endif

		                                        INSN_18251C7D0:

		                                        if (local36 != 0)
                                                    goto INSN_18251C86D
                                                endif

		                                        [instruction error - managed method being called is null]

		                                        if (length4 == 0)
                                                    goto INSN_18251C86D
                                                endif

		                                        game.SetComponentImmediate<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		                                        if (length4 == 0)
                                                    goto INSN_18251C86D
                                                endif

		                                        if (local2 <= local2)
                                                    goto INSN_18251C874
                                                endif
		                                        System.Int64 local39 = 1

		                                        INSN_18251C86D:

		                                        INSN_18251C874:
		                                         += 8

		                                        if (local2 == null)

		                                            if (local39 != 0)
                                                        goto INSN_18251C901
                                                    endif
		                                        endif
                                                

		                                        System.String string = System.String.Format("FAILED TO FIND POSITION FOR VBLOOD UNIT TRACKING! IS CHUNK WITH SPAWN NOT LOADED? PREFABGUID: {0}", local2) //(String format, Object arg0)

		                                        UnityEngine.Debug.LogWarning(string) //(Object message)

		                                        INSN_18251C901:

		                                        game.SetComponentImmediate<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		                                        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit_Server>()

		                                        game.Dispose()
		                                    endif
                                            
		                                endif
                                        
		                                return
		                                throw new System.IndexOutOfRangeException()

		                                INSN_18251C9D8:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit/Server
	System.Void .ctor()

		base..ctor()
		return


