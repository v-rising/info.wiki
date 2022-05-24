Type: <>c__DisplayClass_ChatMessageJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ChatMessageSystem/ProjectM.<>c__DisplayClass_ChatMessageJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity chatMessageEntity, ProjectM.Network.ChatMessageEvent& chatMessage, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local12 = 0

		ProjectM.Network.NetworkId item = .Item

		T item2 = .Item
		ulong local17 = 0
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Boolean isValid = ProjectM.Shared.FixedStringExtensions.IsValid()

		if (isValid != False)

		    if (constant21 <= 5)
		         += constant23

		        if (constant24 != local12)

		            if ( > local12)
		                Unity.Collections.NativeArray`1<ProjectM.Network.User> users = this.users

		                [instruction error - managed method being called is null]

		                if (users == 0)
		                    EntityCommandBufferSafe commandBuffer = this.commandBuffer
		                    System.Int64 timeUTC = this.timeUTC

		                    ProjectM.ServerChatUtils.SendChatMessage()
		                endif
                        
		                local12 += 1
		                local12 += 136
		                  = local12.

		                T item3 = .Item
		                  = .

		                if ( <= local12)
                            goto INSN_181B1D93E
                        endif
		                Unity.Collections.NativeArray`1<ProjectM.Network.User> users2 = this.users

		                [instruction error - managed method being called is null]

		                if (users2 != 0)
                            goto INSN_181B1D419
                        endif

		                T item4 = .Item

		                System.Boolean boolean = .HasComponent(local12) //(Entity entity)

		                if (boolean == False)
                            goto INSN_181B1D419
                        endif

		                T item5 = .Item
		                  = .

		                System.Boolean isAllies = .IsAllies()

		                if (isAllies == False)
                            goto INSN_181B1D419
                        endif
		                EntityCommandBufferSafe commandBuffer2 = this.commandBuffer
		                System.Int64 timeUTC2 = this.timeUTC

		                ProjectM.ServerChatUtils.SendChatMessage()

		                INSN_181B1D419:
		                local12 += 1
		                local12 += 136
		                local12 += 8
		                  = local12.

		                System.Boolean boolean2 = .TryGetValue()

		                if (boolean2 == False)
                            goto INSN_181B1D93E
                        endif

		                System.Boolean boolean3 = .HasComponent()

		                if (boolean3 == False)
                            goto INSN_181B1D93E
                        endif

		                ProjectM.Network.User item6 = .Item
		                  = item6.
		                  = item6.
		                  = item6.
		                System.Byte byte0050 = item6.CharacterName.bytes.byte0050
		                  = item6.

		                System.Boolean boolean4 = ProjectM.Network.User.op_Inequality()

		                if (boolean4 == False)
                            goto INSN_181B1D93E
                        endif
		                EntityCommandBufferSafe commandBuffer3 = this.commandBuffer
		                System.Int64 timeUTC3 = this.timeUTC

		                ProjectM.ServerChatUtils.SendChatMessage()
		                  = local12.

		                T item7 = .Item
		                  = .

		                if ( <= local12)
                            goto INSN_181B1D93E
                        endif
		                Unity.Collections.NativeArray`1<ProjectM.Network.User> users3 = this.users

		                [instruction error - managed method being called is null]

		                if (users3 != 0)
                            goto INSN_181B1D842
                        endif

		                T item8 = .Item

		                System.Boolean boolean5 = .HasComponent(local12) //(Entity entity)

		                if (boolean5 == False)
                            goto INSN_181B1D842
                        endif

		                T item9 = .Item
		                  = .
		                EntityCommandBufferSafe commandBuffer4 = this.commandBuffer
		                System.Int64 timeUTC4 = this.timeUTC

		                ProjectM.ServerChatUtils.SendChatMessage()

		                INSN_181B1D842:
		                local12 += 1
		                local12 += 136
		                local12 += 8

		                if ( == local12)
                            goto INSN_181B1D93E
                        endif

		                if ( <= local12)
                            goto INSN_181B1D93E
                        endif
		                System.Int64 timeUTC5 = this.timeUTC

		                ProjectM.ServerChatUtils.SendChatMessage()
		                local12 += 1
		                System.Int32 136 = 136
		            endif
                    
		        endif
                
		        return
		        isValid -= local17



	Generated Pseudocode:

	Declaring Type: ProjectM.ChatMessageSystem/ProjectM.<>c__DisplayClass_ChatMessageJob
	System.Void ReadFromDisplayClass(ProjectM.ChatMessageSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Collections.NativeArray`1<ProjectM.Network.User> users = displayClass.users
		System.Boolean allowGlobalChat = displayClass.allowGlobalChat
		this.allowGlobalChat = allowGlobalChat
		System.Int64 timeUTC = displayClass.timeUTC
		this.users = users
		this.timeUTC = timeUTC
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntities = displayClass.userEntities
		this.userEntities = userEntities
		this.teamChecker = userEntities
		this.teamChecker = 
		this.teamChecker = userEntities
		this.teamChecker = 
		this.teamChecker = userEntities
		this.teamChecker = 
		this.teamChecker = userEntities
		this.teamChecker = 
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChatMessageSystem/ProjectM.<>c__DisplayClass_ChatMessageJob
	System.Void WriteToDisplayClass(ProjectM.ChatMessageSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Collections.NativeArray`1<ProjectM.Network.User> users = this.users
		displayClass.allowGlobalChat = constant1
		System.Int64 timeUTC = this.timeUTC
		displayClass.users = users
		displayClass.timeUTC = timeUTC
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntities = this.userEntities
		displayClass.userEntities = userEntities
		displayClass.teamChecker = userEntities
		displayClass.teamChecker = 
		displayClass.teamChecker = userEntities
		displayClass.teamChecker = 
		displayClass.teamChecker = userEntities
		displayClass.teamChecker = 
		displayClass.teamChecker = userEntities
		displayClass.teamChecker = 
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = this.networkIdToEntityMap
		displayClass.networkIdToEntityMap = networkIdToEntityMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChatMessageSystem/ProjectM.<>c__DisplayClass_ChatMessageJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ChatMessageSystem/ProjectM.<>c__DisplayClass_ChatMessageJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChatMessageSystem/ProjectM.<>c__DisplayClass_ChatMessageJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ChatMessageSystem/ProjectM.<>c__DisplayClass_ChatMessageJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ChatMessageEvent chatMessageEvent = .For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChatMessageSystem/ProjectM.<>c__DisplayClass_ChatMessageJob
	System.Void ScheduleTimeInitialize(ProjectM.ChatMessageSystem componentSystem, ProjectM.ChatMessageSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ChatMessageSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_NetworkId_0 = constant16
		this._ComponentDataFromEntity_NetworkId_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_User_1 = constant20
		this._ComponentDataFromEntity_User_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Translation_2 = constant24
		this._ComponentDataFromEntity_Translation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Controller> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Controller>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Controller_3 = constant28
		this._ComponentDataFromEntity_Controller_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Team_4 = constant30
		this._ComponentDataFromEntity_Team_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChatMessageSystem/ProjectM.<>c__DisplayClass_ChatMessageJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ChatMessageSystem/ProjectM.<>c__DisplayClass_ChatMessageJob <>c__DisplayClass_ChatMessageJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ChatMessageSystem/ProjectM.<>c__DisplayClass_ChatMessageJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ChatMessageSystem/ProjectM.<>c__DisplayClass_ChatMessageJob>()
		return


