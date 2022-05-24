Type: NetworkEvents


	Generated Pseudocode:

	Declaring Type: NetworkEvents
	static Unity.Entities.Entity SendEvent(Unity.Entities.EntityManager entityManager, T eventData)
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkEventType>()
		local2[0] = componentType
		  = componentType.
		local2[1] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.SendNetworkEventTag>()
		local2[2] = componentType2

		Unity.Entities.Entity entity = .CreateEntity(local2) //(ComponentType[] types)

		.SetComponentData<ProjectM.Network.NetworkEventType>()
		  = entity.
		System.Int32 local7 = entity.Index

		System.Boolean isZeroSized = Unity.Entities.TypeManager.IsZeroSized(local7) //(Int32 typeIndex)

		if (isZeroSized == False)
		      = .

		    .SetComponentData<ProjectM.Network.NetworkEventType>()
		endif
        
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: NetworkEvents
	static Unity.Entities.Entity SendEvent(EntityCommandBufferSafe commandBuffer, T eventData, ProjectM.Network.User& toUser)
		return 



	Generated Pseudocode:

	Declaring Type: NetworkEvents
	static Unity.Entities.Entity SendEvent(Unity.Entities.EntityManager entityManager, T eventData, ProjectM.Network.User& toUser)

		System.ComponentModel.IContainer container = entityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: NetworkEvents
	static Unity.Entities.Entity SendEvent(EntityCommandBufferSafe commandBuffer, T eventData, System.Int32 userIndex)

		Unity.Entities.Entity entity = commandBuffer.CreateEntity()

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		  = entity.

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		commandBuffer.AddComponent<ProjectM.Network.SendNetworkEventTag>(entity) //(Entity e)

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return entity



	Generated Pseudocode:

	Declaring Type: NetworkEvents
	static Unity.Entities.Entity SendEvent(Unity.Entities.EntityManager entityManager, T eventData, System.Int32 userIndex)
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkEventType>()
		local3[0] = componentType
		  = componentType.
		local3[1] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.SendNetworkEventTag>()
		local3[2] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.SendEventToUser>()
		local3[3] = componentType3

		Unity.Entities.Entity entity = .CreateEntity(local3) //(ComponentType[] types)

		.SetComponentData<ProjectM.Network.NetworkEventType>()
		  = entity.
		System.Int32 local9 = entity.Index

		System.Boolean isZeroSized = Unity.Entities.TypeManager.IsZeroSized(local9) //(Int32 typeIndex)

		if (isZeroSized == False)

		    .SetComponentData<ProjectM.Network.NetworkEventType>()
		endif
        

		.SetComponentData<ProjectM.Network.SendEventToUser>()
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: NetworkEvents
	static ProjectM.Network.NetworkEventType GetNetworkEventType()
		return local0



	Generated Pseudocode:

	Declaring Type: NetworkEvents
	static System.Void GetEventId(System.Int32& eventId)

		System.Int32 typeIndex = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.AbortMissionEvent>()

		if (TypeManager != typeIndex)

		    System.Int32 typeIndex2 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Server/AcceptClanInviteResultResponse>()

		    if (TypeManager != typeIndex2)

		        System.Int32 typeIndex3 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.AchievementClaimedServerEvent>()

		        if (TypeManager != typeIndex3)

		            System.Int32 typeIndex4 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ActivateVBloodAbilityEvent>()

		            if (TypeManager != typeIndex4)

		                System.Int32 typeIndex5 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.AdminAuthEvent>()

		                if (TypeManager != typeIndex5)

		                    System.Int32 typeIndex6 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ApplyBuffDebugEvent>()

		                    if (TypeManager != typeIndex6)

		                        System.Int32 typeIndex7 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.BanEvent>()

		                        if (TypeManager != typeIndex7)

		                            System.Int32 typeIndex8 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.BannedEvent_Reponse>()

		                            if (TypeManager != typeIndex8)

		                                System.Int32 typeIndex9 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.BannedEvent_Request>()

		                                if (TypeManager != typeIndex9)

		                                    System.Int32 typeIndex10 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.BecomeObserverEvent>()

		                                    if (TypeManager != typeIndex10)

		                                        System.Int32 typeIndex11 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.BuildTileModelEvent>()

		                                        if (TypeManager != typeIndex11)

		                                            System.Int32 typeIndex12 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.BuildWallpaperEvent>()

		                                            if (TypeManager != typeIndex12)

		                                                System.Int32 typeIndex13 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.CancelEditTileModelEvent>()

		                                                if (TypeManager != typeIndex13)

		                                                    System.Int32 typeIndex14 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CastAbilityServerDebugEvent>()

		                                                    if (TypeManager != typeIndex14)

		                                                        System.Int32 typeIndex15 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CastleAttackedEvent>()

		                                                        if (TypeManager != typeIndex15)

		                                                            System.Int32 typeIndex16 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CastleWallBreachedEvent>()

		                                                            if (TypeManager != typeIndex16)

		                                                                System.Int32 typeIndex17 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChangeBloodDebugEvent>()

		                                                                if (TypeManager != typeIndex17)

		                                                                    System.Int32 typeIndex18 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChangeDurabilityDebugEvent>()

		                                                                    if (TypeManager != typeIndex18)

		                                                                        System.Int32 typeIndex19 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChangeHealthDebugEvent>()

		                                                                        if (TypeManager != typeIndex19)

		                                                                            System.Int32 typeIndex20 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChangeHealthOfClosestToPositionDebugEvent>()

		                                                                            if (TypeManager != typeIndex20)

		                                                                                System.Int32 typeIndex21 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Client/ChangeRole_Request>()

		                                                                                if (TypeManager != typeIndex21)

		                                                                                    System.Int32 typeIndex22 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChangeServantNameEvent>()

		                                                                                    if (TypeManager != typeIndex22)

		                                                                                        System.Int32 typeIndex23 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChangeVBloodDebugEvent>()

		                                                                                        if (TypeManager != typeIndex23)

		                                                                                            System.Int32 typeIndex24 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CharacterHasRespawnedEvent>()

		                                                                                            if (TypeManager != typeIndex24)

		                                                                                                System.Int32 typeIndex25 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CharacterRespawnEvent>()

		                                                                                                if (TypeManager != typeIndex25)

		                                                                                                    System.Int32 typeIndex26 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChatMessageEvent>()

		                                                                                                    if (TypeManager != typeIndex26)

		                                                                                                        System.Int32 typeIndex27 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChatMessageServerEvent>()

		                                                                                                        if (TypeManager != typeIndex27)

		                                                                                                            System.Int32 typeIndex28 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClaimAchievementEvent>()

		                                                                                                            if (TypeManager != typeIndex28)

		                                                                                                                System.Int32 typeIndex29 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.ClaimedAchievementsEvent>()

		                                                                                                                if (TypeManager != typeIndex29)

		                                                                                                                    System.Int32 typeIndex30 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClaimPylonEvent>()

		                                                                                                                    if (TypeManager != typeIndex30)

		                                                                                                                        System.Int32 typeIndex31 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClaimVBloodEvent>()

		                                                                                                                        if (TypeManager != typeIndex31)

		                                                                                                                            System.Int32 typeIndex32 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Server/ClanInvitationResponse>()

		                                                                                                                            if (TypeManager != typeIndex32)

		                                                                                                                                System.Int32 typeIndex33 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Server/ClanInvitationResult>()

		                                                                                                                                if (TypeManager != typeIndex33)

		                                                                                                                                    System.Int32 typeIndex34 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Client/ClanInviteResponse>()

		                                                                                                                                    if (TypeManager != typeIndex34)

		                                                                                                                                        System.Int32 typeIndex35 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Server/ClanModifiedEvent>()

		                                                                                                                                        if (TypeManager != typeIndex35)

		                                                                                                                                            System.Int32 typeIndex36 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClientActionResponseEvent>()

		                                                                                                                                            if (TypeManager != typeIndex36)

		                                                                                                                                                System.Int32 typeIndex37 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClientSalvageEvent>()

		                                                                                                                                                if (TypeManager != typeIndex37)

		                                                                                                                                                    System.Int32 typeIndex38 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CompleteAllAchievementsEvent>()

		                                                                                                                                                    if (TypeManager != typeIndex38)

		                                                                                                                                                        System.Int32 typeIndex39 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CompleteJournalDebugEvent>()

		                                                                                                                                                        if (TypeManager != typeIndex39)

		                                                                                                                                                            System.Int32 typeIndex40 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ControlDebugEvent>()

		                                                                                                                                                            if (TypeManager != typeIndex40)

		                                                                                                                                                                System.Int32 typeIndex41 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CrashDebugEvent>()

		                                                                                                                                                                if (TypeManager != typeIndex41)

		                                                                                                                                                                    System.Int32 typeIndex42 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CreateCharacterEvent>()

		                                                                                                                                                                    if (TypeManager != typeIndex42)

		                                                                                                                                                                        System.Int32 typeIndex43 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CreateCharacterResponseEvent>()

		                                                                                                                                                                        if (TypeManager != typeIndex43)

		                                                                                                                                                                            System.Int32 typeIndex44 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Client/CreateClan_Request>()

		                                                                                                                                                                            if (TypeManager != typeIndex44)

		                                                                                                                                                                                System.Int32 typeIndex45 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Server/CreateClan_Response>()

		                                                                                                                                                                                if (TypeManager != typeIndex45)

		                                                                                                                                                                                    System.Int32 typeIndex46 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CustomizationDebugEvent>()

		                                                                                                                                                                                    if (TypeManager != typeIndex46)

		                                                                                                                                                                                        System.Int32 typeIndex47 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CustomizeCharacterEvent>()

		                                                                                                                                                                                        if (TypeManager != typeIndex47)

		                                                                                                                                                                                            System.Int32 typeIndex48 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.DeauthAdminEvent>()

		                                                                                                                                                                                            if (TypeManager != typeIndex48)

		                                                                                                                                                                                                System.Int32 typeIndex49 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.TeleportEvents_ToServer/DebugTeleportToEntityEvent>()

		                                                                                                                                                                                                if (TypeManager != typeIndex49)

		                                                                                                                                                                                                    System.Int32 typeIndex50 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.TeleportEvents_ToServer/DebugTeleportToNetherEvent>()

		                                                                                                                                                                                                    if (TypeManager != typeIndex50)

		                                                                                                                                                                                                        System.Int32 typeIndex51 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.DeleteMapMarkerEvent>()

		                                                                                                                                                                                                        if (TypeManager != typeIndex51)

		                                                                                                                                                                                                            System.Int32 typeIndex52 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.DestroyDeadDebugEvent>()

		                                                                                                                                                                                                            if (TypeManager != typeIndex52)

		                                                                                                                                                                                                                System.Int32 typeIndex53 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.DestroyDebugEvent>()

		                                                                                                                                                                                                                if (TypeManager != typeIndex53)

		                                                                                                                                                                                                                    System.Int32 typeIndex54 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.DestroyPylonEvent>()

		                                                                                                                                                                                                                    if (TypeManager != typeIndex54)

		                                                                                                                                                                                                                        System.Int32 typeIndex55 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.DiscoveredMapZonesEvent>()

		                                                                                                                                                                                                                        if (TypeManager != typeIndex55)

		                                                                                                                                                                                                                            System.Int32 typeIndex56 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.DiscoverResearchEvent>()

		                                                                                                                                                                                                                            if (TypeManager != typeIndex56)

		                                                                                                                                                                                                                                System.Int32 typeIndex57 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.DismantleTileModelEvent>()

		                                                                                                                                                                                                                                if (TypeManager != typeIndex57)

		                                                                                                                                                                                                                                    System.Int32 typeIndex58 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.DropEquippedItemEvent>()



	Generated Pseudocode:

	Declaring Type: NetworkEvents
	static System.String GetNetworkEventName(System.Int32 eventId)

		NetworkEvents.GetEventName()
		return local2



	Generated Pseudocode:

	Declaring Type: NetworkEvents
	static System.Void GetEventName(System.Int32 eventId, System.String& name)

		if (eventId > -84973825)

		    if (eventId > 0x3952F856)

		        if (eventId > 0x6027A7EB)

		            if (eventId > 0x6BA71C1E)

		                if (eventId > 0x73088D9B)

		                    if (eventId > 0x77D10751)

		                        if (eventId == 0x7B1D9A50)
		                            name. = "ChangeRole_Request"
		                        endif
                                

		                        if (eventId != 0x7DE604F8)
                                    goto INSN_184CFBE89
                                endif
		                        name. = "EditClan"

		                        INSN_184CFBE89:

		                        if (eventId != 0x7F2EE865)
                                    goto INSN_184CFDE5B
                                endif
		                    endif
                            

		                    if (eventId != 0x74C53A65)
                                goto INSN_184CFBEE3
                            endif
		                    name. = "DebugTeleportToEntityEvent"

		                    INSN_184CFBEE3:

		                    if (eventId != 0x763D86EC)
                                goto INSN_184CFBF0E
                            endif

		                    INSN_184CFBF0E:

		                    if (eventId != 0x77D10751)
                                goto INSN_184CFDE5B
                            endif
		                endif
                        

		                if (eventId <= 0x6F446947)
                            goto INSN_184CFBFCE
                        endif

		                if (eventId != 0x72633885)
                            goto INSN_184CFBF74
                        endif
		                name. = "SendOnMissionEvent"

		                INSN_184CFBF74:

		                if (eventId != 0x72EE6DB5)
                            goto INSN_184CFBF9F
                        endif

		                INSN_184CFBF9F:

		                if (eventId != 0x73088D9B)
                            goto INSN_184CFDE5B
                        endif

		                INSN_184CFBFCE:

		                if (eventId != 0x6EEA938A)
                            goto INSN_184CFBFF9
                        endif

		                INSN_184CFBFF9:

		                if (eventId != 0x6F446947)
                            goto INSN_184CFDE5B
                        endif
		            endif
                    

		            if (eventId <= 0x639ABB8E)
                        goto INSN_184CFC14A
                    endif

		            if (eventId <= 0x67FA7210)
                        goto INSN_184CFC0C5
                    endif

		            if (eventId != 0x6878ED70)
                        goto INSN_184CFC06B
                    endif
		            name. = "ControlDebugEvent"

		            INSN_184CFC06B:

		            if (eventId != 0x69F12673)
                        goto INSN_184CFC096
                    endif

		            INSN_184CFC096:

		            if (eventId != 0x6BA71C1E)
                        goto INSN_184CFDE5B
                    endif

		            INSN_184CFC0C5:

		            if (eventId != 0x6462AD89)
                        goto INSN_184CFC0F0
                    endif

		            INSN_184CFC0F0:

		            if (eventId != 0x6793B5C4)
                        goto INSN_184CFC11B
                    endif

		            INSN_184CFC11B:

		            if (eventId != 0x67FA7210)
                        goto INSN_184CFDE5B
                    endif

		            INSN_184CFC14A:

		            if (eventId <= 0x6238EB0F)
                        goto INSN_184CFC1DB
                    endif

		            if (eventId != 0x6348D3B4)
                        goto INSN_184CFC181
                    endif

		            INSN_184CFC181:

		            if (eventId != 0x6387C97E)
                        goto INSN_184CFC1AC
                    endif

		            INSN_184CFC1AC:

		            if (eventId != 0x639ABB8E)
                        goto INSN_184CFDE5B
                    endif

		            INSN_184CFC1DB:

		            if (eventId != 0x60F28D09)
                        goto INSN_184CFC206
                    endif

		            INSN_184CFC206:

		            if (eventId != 0x6238EB0F)
                        goto INSN_184CFDE5B
                    endif
		        endif
                

		        if (eventId <= 0x49713CEB)
                    goto INSN_184CFC44E
                endif

		        if (eventId <= 0x5506D0A0)
                    goto INSN_184CFC363
                endif

		        if (eventId <= 0x59E3200B)
                    goto INSN_184CFC2DE
                endif

		        if (eventId != 0x5B49C71F)
                    goto INSN_184CFC284
                endif
		        name. = "ResetServerLogsEvent"

		        INSN_184CFC284:

		        if (eventId != 0x5B6F5D7D)
                    goto INSN_184CFC2AF
                endif

		        INSN_184CFC2AF:

		        if (eventId != 0x6027A7EB)
                    goto INSN_184CFDE5B
                endif

		        INSN_184CFC2DE:

		        if (eventId != 0x57442990)
                    goto INSN_184CFC309
                endif

		        INSN_184CFC309:

		        if (eventId != 0x59117559)
                    goto INSN_184CFC334
                endif

		        INSN_184CFC334:

		        if (eventId != 0x59E3200B)
                    goto INSN_184CFDE5B
                endif

		        INSN_184CFC363:

		        if (eventId <= 0x4DBB609C)
                    goto INSN_184CFC3F4
                endif

		        if (eventId != 0x539BB86C)
                    goto INSN_184CFC39A
                endif

		        INSN_184CFC39A:

		        if (eventId != 0x53B045FB)
                    goto INSN_184CFC3C5
                endif

		        INSN_184CFC3C5:

		        if (eventId != 0x5506D0A0)
                    goto INSN_184CFDE5B
                endif

		        INSN_184CFC3F4:

		        if (eventId != 0x4B3BE387)
                    goto INSN_184CFC41F
                endif

		        INSN_184CFC41F:

		        if (eventId != 0x4DBB609C)
                    goto INSN_184CFDE5B
                endif

		        INSN_184CFC44E:

		        if (eventId <= 0x4175BBC9)
                    goto INSN_184CFC545
                endif

		        if (eventId <= 0x45074491)
                    goto INSN_184CFC4EB
                endif

		        if (eventId != 0x4567277F)
                    goto INSN_184CFC491
                endif

		        INSN_184CFC491:

		        if (eventId != 0x491BA0D2)
                    goto INSN_184CFC4BC
                endif

		        INSN_184CFC4BC:

		        if (eventId != 0x49713CEB)
                    goto INSN_184CFDE5B
                endif

		        INSN_184CFC4EB:

		        if (eventId != 0x41D1B4AB)
                    goto INSN_184CFC516
                endif

		        INSN_184CFC516:

		        if (eventId != 0x45074491)
                    goto INSN_184CFDE5B
                endif

		        INSN_184CFC545:

		        if (eventId <= 0x3BF1EDCD)
                    goto INSN_184CFC5D6
                endif

		        if (eventId != 0x3D1400D0)
                    goto INSN_184CFC57C
                endif

		        INSN_184CFC57C:

		        if (eventId != 0x3E072777)
                    goto INSN_184CFC5A7
                endif

		        INSN_184CFC5A7:

		        if (eventId != 0x4175BBC9)
                    goto INSN_184CFDE5B
                endif

		        INSN_184CFC5D6:

		        if (eventId != 0x3A735874)
                    goto INSN_184CFC601
                endif

		        INSN_184CFC601:

		        if (eventId != 0x3BF1EDCD)
                    goto INSN_184CFDE5B
                endif
		    endif
            

		    if (eventId <= 0x15F64D52)
                goto INSN_184CFCA37
            endif

		    if (eventId <= 0x217331CB)
                goto INSN_184CFC855
            endif

		    if (eventId <= 0x2AA238B6)
                goto INSN_184CFC76A
            endif

		    if (eventId <= 0x33243983)
                goto INSN_184CFC6E5
            endif

		    if (eventId != 0x33657C6E)
                goto INSN_184CFC68B
            endif
		    name. = "RepairEquippedItemEvent"

		    INSN_184CFC68B:

		    if (eventId != 0x341D7E68)
                goto INSN_184CFC6B6
            endif

		    INSN_184CFC6B6:

		    if (eventId != 0x3952F856)
                goto INSN_184CFDE5B
            endif

		    INSN_184CFC6E5:

		    if (eventId != 0x2BB9FDDD)
                goto INSN_184CFC710
            endif

		    INSN_184CFC710:

		    if (eventId != 0x31335B3A)
                goto INSN_184CFC73B
            endif

		    INSN_184CFC73B:

		    if (eventId != 0x33243983)
                goto INSN_184CFDE5B
            endif

		    INSN_184CFC76A:

		    if (eventId <= 0x252C1107)
                goto INSN_184CFC7FB
            endif

		    if (eventId != 0x2874D961)
                goto INSN_184CFC7A1
            endif

		    INSN_184CFC7A1:

		    if (eventId != 0x2A44112E)
                goto INSN_184CFC7CC
            endif

		    INSN_184CFC7CC:

		    if (eventId != 0x2AA238B6)
                goto INSN_184CFDE5B
            endif

		    INSN_184CFC7FB:

		    if (eventId != 0x23038193)
                goto INSN_184CFC826
            endif

		    INSN_184CFC826:

		    if (eventId != 0x252C1107)
                goto INSN_184CFDE5B
            endif

		    INSN_184CFC855:

		    if (eventId <= 0x1E82330F)
                goto INSN_184CFC94C
            endif

		    if (eventId <= 0x1F6D8B55)
                goto INSN_184CFC8F2
            endif

		    if (eventId != 0x1FF92B02)
                goto INSN_184CFC898
            endif

		    INSN_184CFC898:

		    if (eventId != 0x20CBBCC3)
                goto INSN_184CFC8C3
            endif

		    INSN_184CFC8C3:

		    if (eventId != 0x217331CB)
                goto INSN_184CFDE5B
            endif

		    INSN_184CFC8F2:

		    if (eventId != 0x1EFFC0BA)
                goto INSN_184CFC91D
            endif

		    INSN_184CFC91D:

		    if (eventId != 0x1F6D8B55)
                goto INSN_184CFDE5B
            endif

		    INSN_184CFC94C:

		    if (eventId <= 0x18AD5C96)
                goto INSN_184CFC9DD
            endif


