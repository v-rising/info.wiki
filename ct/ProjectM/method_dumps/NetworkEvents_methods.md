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

		if (constant1 == 0)
		endif
        

		System.Int32 typeIndex = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.AbortMissionEvent>()

		if (il2cppMethodInfo == typeIndex)
            goto INSN_18400C12F
        endif

		System.Int32 typeIndex2 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Server/AcceptClanInviteResultResponse>()

		if (il2cppMethodInfo == typeIndex2)
            goto INSN_18400C11E
        endif

		System.Int32 typeIndex3 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.AchievementClaimedServerEvent>()

		if (il2cppMethodInfo == typeIndex3)
            goto INSN_18400C10D
        endif

		System.Int32 typeIndex4 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ActivateVBloodAbilityEvent>()

		if (il2cppMethodInfo == typeIndex4)
            goto INSN_18400C0FC
        endif

		System.Int32 typeIndex5 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.AdminAuthEvent>()

		if (il2cppMethodInfo == typeIndex5)
            goto INSN_18400C0EB
        endif

		System.Int32 typeIndex6 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ApplyBuffDebugEvent>()

		if (il2cppMethodInfo == typeIndex6)
            goto INSN_18400C0DA
        endif

		System.Int32 typeIndex7 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.BanEvent>()

		if (il2cppMethodInfo == typeIndex7)
            goto INSN_18400C0C9
        endif

		System.Int32 typeIndex8 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.BannedEvent_Reponse>()

		if (il2cppMethodInfo == typeIndex8)
            goto INSN_18400C0B8
        endif

		System.Int32 typeIndex9 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.BannedEvent_Request>()

		if (il2cppMethodInfo == typeIndex9)
            goto INSN_18400C0A7
        endif

		System.Int32 typeIndex10 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.BecomeObserverEvent>()

		if (il2cppMethodInfo == typeIndex10)
            goto INSN_18400C096
        endif

		System.Int32 typeIndex11 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.BuildTileModelEvent>()

		if (il2cppMethodInfo == typeIndex11)
            goto INSN_18400C085
        endif

		System.Int32 typeIndex12 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.BuildWallpaperEvent>()

		if (il2cppMethodInfo == typeIndex12)
            goto INSN_18400C074
        endif

		System.Int32 typeIndex13 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.CancelEditTileModelEvent>()

		if (il2cppMethodInfo == typeIndex13)
            goto INSN_18400C063
        endif

		System.Int32 typeIndex14 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CastAbilityServerDebugEvent>()

		if (il2cppMethodInfo == typeIndex14)
            goto INSN_18400C052
        endif

		System.Int32 typeIndex15 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CastleAttackedEvent>()

		if (il2cppMethodInfo == typeIndex15)
            goto INSN_18400C041
        endif

		System.Int32 typeIndex16 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CastleWallBreachedEvent>()

		if (il2cppMethodInfo == typeIndex16)
            goto INSN_18400C030
        endif

		System.Int32 typeIndex17 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChangeBloodDebugEvent>()

		if (il2cppMethodInfo == typeIndex17)
            goto INSN_18400C01F
        endif

		System.Int32 typeIndex18 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChangeDurabilityDebugEvent>()

		if (il2cppMethodInfo == typeIndex18)
            goto INSN_18400C00E
        endif

		System.Int32 typeIndex19 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChangeHealthDebugEvent>()

		if (il2cppMethodInfo == typeIndex19)
            goto INSN_18400BFFD
        endif

		System.Int32 typeIndex20 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChangeHealthOfClosestToPositionDebugEvent>()

		if (il2cppMethodInfo == typeIndex20)
            goto INSN_18400BFEC
        endif

		System.Int32 typeIndex21 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Client/ChangeRole_Request>()

		if (il2cppMethodInfo == typeIndex21)
            goto INSN_18400BFDB
        endif

		System.Int32 typeIndex22 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChangeServantNameEvent>()

		if (il2cppMethodInfo == typeIndex22)
            goto INSN_18400BFCA
        endif

		System.Int32 typeIndex23 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChangeVBloodDebugEvent>()

		if (il2cppMethodInfo == typeIndex23)
            goto INSN_18400BFB9
        endif

		System.Int32 typeIndex24 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CharacterHasRespawnedEvent>()

		if (il2cppMethodInfo == typeIndex24)
            goto INSN_18400BFA8
        endif

		System.Int32 typeIndex25 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CharacterRespawnEvent>()

		if (il2cppMethodInfo == typeIndex25)
            goto INSN_18400BF97
        endif

		System.Int32 typeIndex26 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChatMessageEvent>()

		if (il2cppMethodInfo == typeIndex26)
            goto INSN_18400BF86
        endif

		System.Int32 typeIndex27 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ChatMessageServerEvent>()

		if (il2cppMethodInfo == typeIndex27)
            goto INSN_18400BF75
        endif

		System.Int32 typeIndex28 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClaimAchievementEvent>()

		if (il2cppMethodInfo == typeIndex28)
            goto INSN_18400BF64
        endif

		System.Int32 typeIndex29 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.ClaimedAchievementsEvent>()

		if (il2cppMethodInfo == typeIndex29)
            goto INSN_18400BF53
        endif

		System.Int32 typeIndex30 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClaimPylonEvent>()

		if (il2cppMethodInfo == typeIndex30)
            goto INSN_18400BF42
        endif

		System.Int32 typeIndex31 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClaimVBloodEvent>()

		if (il2cppMethodInfo == typeIndex31)
            goto INSN_18400BF31
        endif

		System.Int32 typeIndex32 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Server/ClanInvitationResponse>()

		if (il2cppMethodInfo == typeIndex32)
            goto INSN_18400BF20
        endif

		System.Int32 typeIndex33 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Server/ClanInvitationResult>()

		if (il2cppMethodInfo == typeIndex33)
            goto INSN_18400BF0F
        endif

		System.Int32 typeIndex34 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Client/ClanInviteResponse>()

		if (il2cppMethodInfo == typeIndex34)
            goto INSN_18400BEFE
        endif

		System.Int32 typeIndex35 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Server/ClanModifiedEvent>()

		if (il2cppMethodInfo == typeIndex35)
            goto INSN_18400BEED
        endif

		System.Int32 typeIndex36 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClientActionResponseEvent>()

		if (il2cppMethodInfo == typeIndex36)
            goto INSN_18400BEDC
        endif

		System.Int32 typeIndex37 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClientSalvageEvent>()

		if (il2cppMethodInfo == typeIndex37)
            goto INSN_18400BECB
        endif

		System.Int32 typeIndex38 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CompleteAllAchievementsEvent>()

		if (il2cppMethodInfo == typeIndex38)
            goto INSN_18400BEBA
        endif

		System.Int32 typeIndex39 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CompleteJournalDebugEvent>()

		if (il2cppMethodInfo == typeIndex39)
            goto INSN_18400BEA9
        endif

		System.Int32 typeIndex40 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ControlDebugEvent>()

		if (il2cppMethodInfo == typeIndex40)
            goto INSN_18400BE98
        endif

		System.Int32 typeIndex41 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CrashDebugEvent>()

		if (il2cppMethodInfo == typeIndex41)
            goto INSN_18400BE87
        endif

		System.Int32 typeIndex42 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CreateCharacterEvent>()

		if (il2cppMethodInfo == typeIndex42)
            goto INSN_18400BE76
        endif

		System.Int32 typeIndex43 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CreateCharacterResponseEvent>()

		if (il2cppMethodInfo == typeIndex43)
            goto INSN_18400BE65
        endif

		System.Int32 typeIndex44 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Client/CreateClan_Request>()

		if (il2cppMethodInfo == typeIndex44)
            goto INSN_18400BE54
        endif

		System.Int32 typeIndex45 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.ClanEvents_Server/CreateClan_Response>()

		if (il2cppMethodInfo == typeIndex45)
            goto INSN_18400BE43
        endif

		System.Int32 typeIndex46 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CustomizationDebugEvent>()

		if (il2cppMethodInfo == typeIndex46)
            goto INSN_18400BE32
        endif

		System.Int32 typeIndex47 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.CustomizeCharacterEvent>()

		if (il2cppMethodInfo == typeIndex47)
            goto INSN_18400BE21
        endif

		System.Int32 typeIndex48 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.DeauthAdminEvent>()

		if (il2cppMethodInfo == typeIndex48)
            goto INSN_18400BE10
        endif

		System.Int32 typeIndex49 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.TeleportEvents_ToServer/DebugTeleportToEntityEvent>()

		if (il2cppMethodInfo == typeIndex49)
            goto INSN_18400BDFF
        endif

		System.Int32 typeIndex50 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.TeleportEvents_ToServer/DebugTeleportToNetherEvent>()

		if (il2cppMethodInfo == typeIndex50)
            goto INSN_18400BDEE
        endif

		System.Int32 typeIndex51 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.DeleteMapMarkerEvent>()

		if (il2cppMethodInfo == typeIndex51)
            goto INSN_18400BDDD
        endif

		System.Int32 typeIndex52 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.DestroyDeadDebugEvent>()

		if (il2cppMethodInfo == typeIndex52)
            goto INSN_18400BDCC
        endif

		System.Int32 typeIndex53 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.DestroyDebugEvent>()

		if (il2cppMethodInfo == typeIndex53)
            goto INSN_18400BDBB
        endif

		System.Int32 typeIndex54 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.DestroyPylonEvent>()

		if (il2cppMethodInfo == typeIndex54)
            goto INSN_18400BDAA
        endif

		System.Int32 typeIndex55 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.DiscoveredMapZonesEvent>()

		if (il2cppMethodInfo == typeIndex55)
            goto INSN_18400BD99
        endif

		System.Int32 typeIndex56 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.Network.DiscoverResearchEvent>()

		if (il2cppMethodInfo == typeIndex56)
            goto INSN_18400BD88
        endif

		System.Int32 typeIndex57 = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.DismantleTileModelEvent>()

		if (il2cppMethodInfo == typeIndex57)
            goto INSN_18400BD77
        endif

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
                                    goto INSN_1835DA189
                                endif
		                        name. = "EditClan"

		                        INSN_1835DA189:

		                        if (eventId != 0x7F2EE865)
                                    goto INSN_1835DC15B
                                endif
		                    endif
                            

		                    if (eventId != 0x74C53A65)
                                goto INSN_1835DA1E3
                            endif
		                    name. = "DebugTeleportToEntityEvent"

		                    INSN_1835DA1E3:

		                    if (eventId != 0x763D86EC)
                                goto INSN_1835DA20E
                            endif

		                    INSN_1835DA20E:

		                    if (eventId != 0x77D10751)
                                goto INSN_1835DC15B
                            endif
		                endif
                        

		                if (eventId <= 0x6F446947)
                            goto INSN_1835DA2CE
                        endif

		                if (eventId != 0x72633885)
                            goto INSN_1835DA274
                        endif
		                name. = "SendOnMissionEvent"

		                INSN_1835DA274:

		                if (eventId != 0x72EE6DB5)
                            goto INSN_1835DA29F
                        endif

		                INSN_1835DA29F:

		                if (eventId != 0x73088D9B)
                            goto INSN_1835DC15B
                        endif

		                INSN_1835DA2CE:

		                if (eventId != 0x6EEA938A)
                            goto INSN_1835DA2F9
                        endif

		                INSN_1835DA2F9:

		                if (eventId != 0x6F446947)
                            goto INSN_1835DC15B
                        endif
		            endif
                    

		            if (eventId <= 0x639ABB8E)
                        goto INSN_1835DA44A
                    endif

		            if (eventId <= 0x67FA7210)
                        goto INSN_1835DA3C5
                    endif

		            if (eventId != 0x6878ED70)
                        goto INSN_1835DA36B
                    endif
		            name. = "ControlDebugEvent"

		            INSN_1835DA36B:

		            if (eventId != 0x69F12673)
                        goto INSN_1835DA396
                    endif

		            INSN_1835DA396:

		            if (eventId != 0x6BA71C1E)
                        goto INSN_1835DC15B
                    endif

		            INSN_1835DA3C5:

		            if (eventId != 0x6462AD89)
                        goto INSN_1835DA3F0
                    endif

		            INSN_1835DA3F0:

		            if (eventId != 0x6793B5C4)
                        goto INSN_1835DA41B
                    endif

		            INSN_1835DA41B:

		            if (eventId != 0x67FA7210)
                        goto INSN_1835DC15B
                    endif

		            INSN_1835DA44A:

		            if (eventId <= 0x6238EB0F)
                        goto INSN_1835DA4DB
                    endif

		            if (eventId != 0x6348D3B4)
                        goto INSN_1835DA481
                    endif

		            INSN_1835DA481:

		            if (eventId != 0x6387C97E)
                        goto INSN_1835DA4AC
                    endif

		            INSN_1835DA4AC:

		            if (eventId != 0x639ABB8E)
                        goto INSN_1835DC15B
                    endif

		            INSN_1835DA4DB:

		            if (eventId != 0x60F28D09)
                        goto INSN_1835DA506
                    endif

		            INSN_1835DA506:

		            if (eventId != 0x6238EB0F)
                        goto INSN_1835DC15B
                    endif
		        endif
                

		        if (eventId <= 0x49713CEB)
                    goto INSN_1835DA74E
                endif

		        if (eventId <= 0x5506D0A0)
                    goto INSN_1835DA663
                endif

		        if (eventId <= 0x59E3200B)
                    goto INSN_1835DA5DE
                endif

		        if (eventId != 0x5B49C71F)
                    goto INSN_1835DA584
                endif
		        name. = "ResetServerLogsEvent"

		        INSN_1835DA584:

		        if (eventId != 0x5B6F5D7D)
                    goto INSN_1835DA5AF
                endif

		        INSN_1835DA5AF:

		        if (eventId != 0x6027A7EB)
                    goto INSN_1835DC15B
                endif

		        INSN_1835DA5DE:

		        if (eventId != 0x57442990)
                    goto INSN_1835DA609
                endif

		        INSN_1835DA609:

		        if (eventId != 0x59117559)
                    goto INSN_1835DA634
                endif

		        INSN_1835DA634:

		        if (eventId != 0x59E3200B)
                    goto INSN_1835DC15B
                endif

		        INSN_1835DA663:

		        if (eventId <= 0x4DBB609C)
                    goto INSN_1835DA6F4
                endif

		        if (eventId != 0x539BB86C)
                    goto INSN_1835DA69A
                endif

		        INSN_1835DA69A:

		        if (eventId != 0x53B045FB)
                    goto INSN_1835DA6C5
                endif

		        INSN_1835DA6C5:

		        if (eventId != 0x5506D0A0)
                    goto INSN_1835DC15B
                endif

		        INSN_1835DA6F4:

		        if (eventId != 0x4B3BE387)
                    goto INSN_1835DA71F
                endif

		        INSN_1835DA71F:

		        if (eventId != 0x4DBB609C)
                    goto INSN_1835DC15B
                endif

		        INSN_1835DA74E:

		        if (eventId <= 0x4175BBC9)
                    goto INSN_1835DA845
                endif

		        if (eventId <= 0x45074491)
                    goto INSN_1835DA7EB
                endif

		        if (eventId != 0x4567277F)
                    goto INSN_1835DA791
                endif

		        INSN_1835DA791:

		        if (eventId != 0x491BA0D2)
                    goto INSN_1835DA7BC
                endif

		        INSN_1835DA7BC:

		        if (eventId != 0x49713CEB)
                    goto INSN_1835DC15B
                endif

		        INSN_1835DA7EB:

		        if (eventId != 0x41D1B4AB)
                    goto INSN_1835DA816
                endif

		        INSN_1835DA816:

		        if (eventId != 0x45074491)
                    goto INSN_1835DC15B
                endif

		        INSN_1835DA845:

		        if (eventId <= 0x3BF1EDCD)
                    goto INSN_1835DA8D6
                endif

		        if (eventId != 0x3D1400D0)
                    goto INSN_1835DA87C
                endif

		        INSN_1835DA87C:

		        if (eventId != 0x3E072777)
                    goto INSN_1835DA8A7
                endif

		        INSN_1835DA8A7:

		        if (eventId != 0x4175BBC9)
                    goto INSN_1835DC15B
                endif

		        INSN_1835DA8D6:

		        if (eventId != 0x3A735874)
                    goto INSN_1835DA901
                endif

		        INSN_1835DA901:

		        if (eventId != 0x3BF1EDCD)
                    goto INSN_1835DC15B
                endif
		    endif
            

		    if (eventId <= 0x15F64D52)
                goto INSN_1835DAD37
            endif

		    if (eventId <= 0x217331CB)
                goto INSN_1835DAB55
            endif

		    if (eventId <= 0x2AA238B6)
                goto INSN_1835DAA6A
            endif

		    if (eventId <= 0x33243983)
                goto INSN_1835DA9E5
            endif

		    if (eventId != 0x33657C6E)
                goto INSN_1835DA98B
            endif
		    name. = "RepairEquippedItemEvent"

		    INSN_1835DA98B:

		    if (eventId != 0x341D7E68)
                goto INSN_1835DA9B6
            endif

		    INSN_1835DA9B6:

		    if (eventId != 0x3952F856)
                goto INSN_1835DC15B
            endif

		    INSN_1835DA9E5:

		    if (eventId != 0x2BB9FDDD)
                goto INSN_1835DAA10
            endif

		    INSN_1835DAA10:

		    if (eventId != 0x31335B3A)
                goto INSN_1835DAA3B
            endif

		    INSN_1835DAA3B:

		    if (eventId != 0x33243983)
                goto INSN_1835DC15B
            endif

		    INSN_1835DAA6A:

		    if (eventId <= 0x252C1107)
                goto INSN_1835DAAFB
            endif

		    if (eventId != 0x2874D961)
                goto INSN_1835DAAA1
            endif

		    INSN_1835DAAA1:

		    if (eventId != 0x2A44112E)
                goto INSN_1835DAACC
            endif

		    INSN_1835DAACC:

		    if (eventId != 0x2AA238B6)
                goto INSN_1835DC15B
            endif

		    INSN_1835DAAFB:

		    if (eventId != 0x23038193)
                goto INSN_1835DAB26
            endif

		    INSN_1835DAB26:

		    if (eventId != 0x252C1107)
                goto INSN_1835DC15B
            endif

		    INSN_1835DAB55:

		    if (eventId <= 0x1E82330F)
                goto INSN_1835DAC4C
            endif

		    if (eventId <= 0x1F6D8B55)
                goto INSN_1835DABF2
            endif

		    if (eventId != 0x1FF92B02)
                goto INSN_1835DAB98
            endif

		    INSN_1835DAB98:

		    if (eventId != 0x20CBBCC3)
                goto INSN_1835DABC3
            endif

		    INSN_1835DABC3:

		    if (eventId != 0x217331CB)
                goto INSN_1835DC15B
            endif

		    INSN_1835DABF2:

		    if (eventId != 0x1EFFC0BA)
                goto INSN_1835DAC1D
            endif

		    INSN_1835DAC1D:

		    if (eventId != 0x1F6D8B55)
                goto INSN_1835DC15B
            endif

		    INSN_1835DAC4C:

		    if (eventId <= 0x18AD5C96)
                goto INSN_1835DACDD
            endif


