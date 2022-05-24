Type: WaypointUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.WaypointUtility
	static System.Boolean IsWaypointUnlocked(Unity.Entities.Entity user, Unity.Entities.Entity waypoint, Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> getUnlockedWaypoints, Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> getWaypoint, ProjectM.SyncedServerDebugSettings& serverDebugSettings, ProjectM.ServerGameBalanceSettings& balanceSettings)
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = getWaypoint.HasComponent(waypoint) //(Entity entity)

		if (boolean != False)

		    ProjectM.ChunkWaypoint item = getWaypoint.Item

		    if (item != 0)
                goto INSN_1827E861E
            endif

		    System.Boolean boolean2 = getUnlockedWaypoints.HasComponent(user) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        System.Int32 length = .Length

		        if (length > 0)

		            T item3 = .Item
		              = .

		            System.Boolean boolean3 = .TryGetSyncedEntity(local7) //(Entity& entity)

		            if (boolean3 != False)

		                [instruction error - managed method being called is null]

		                if (boolean3 != False)
                            goto INSN_1827E8611
                        endif
		            endif
                    
		            local7 += 1

		            System.Int32 length2 = .Length

		            INSN_1827E8611:
		        endif
                
		    else

		        INSN_1827E861E:
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.WaypointUtility
	static System.Boolean IsWaypointUnlocked(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity user, Unity.Entities.Entity waypoint, ProjectM.SyncedServerDebugSettings serverDebugSettings, ProjectM.ServerGameBalanceSettings balanceSettings)
		ulong local5 = 0
		ulong local6 = 0
		System.Boolean allWaypointsUnlocked = serverDebugSettings.AllWaypointsUnlocked

		if (allWaypointsUnlocked == False)

		    System.Boolean boolean = .HasComponent<ProjectM.ChunkWaypoint>(waypoint) //(Entity entity)

		    if (boolean != False)

		        ProjectM.ChunkWaypoint componentData = .GetComponentData<ProjectM.ChunkWaypoint>(waypoint) //(Entity entity)

		        if (componentData != 0)
                    goto INSN_1827E882E
                endif

		        System.Boolean boolean2 = .HasComponent<ProjectM.UnlockedWaypointElement>(user) //(Entity entity)

		        if (boolean2 != False)

		            Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedWaypointElement> buffer = .GetBuffer<ProjectM.UnlockedWaypointElement>(user) //(Entity entity)

		            System.Int32 length = .Length

		            if (length > 0)

		                T item = .Item
		                  = .

		                System.Boolean boolean3 = .TryGetSyncedEntity(local6) //(Entity& entity)

		                if (boolean3 != False)

		                    [instruction error - managed method being called is null]

		                    if (boolean3 != False)
                                goto INSN_1827E8821
                            endif
		                endif
                        
		                local6 += 1

		                System.Int32 length2 = .Length

		                INSN_1827E8821:
		            endif
                    
		        else
		        else
		        endif
                
		        return True


