Type: <>c__DisplayClass_HandleServantMissionStartedEvents


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	System.Void OriginalLambdaBody(Unity.Entities.Entity& entity, ProjectM.Network.PvPToggleEvent& evt)
		ulong local3 = 0

		if (constant1 != 0)

		    if (constant1 != 0)

		        if (constant1 != 0)

		            if (constant1 == 1)
		                //UNKNOWN CLASS OFFSET READ HERE
		            else
		                //UNKNOWN CLASS OFFSET READ HERE
		            else
		                //UNKNOWN CLASS OFFSET READ HERE
		            else
		                //UNKNOWN CLASS OFFSET READ HERE
		            endif
                    

		            System.Boolean isEmpty = .IsEmpty

		            if (isEmpty != False)
                        goto INSN_1846D1832
                    endif
		            EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer
		            System.Int64 local8 = 1

		            System.String string = StunLocalization.Localization.Get(local3, local8) //(LocalizationKey key, Boolean logIfNotExists)

		            ProjectM.ClientSystemChatUtils.AddLocalSystemMessage(postUpdateCommandBuffer, string) //(EntityCommandBufferSafe commandBuffer, String message)

		            INSN_1846D1832:
		            return
		            throw new System.NullReferenceException()
		        endif
                
		        System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		        argumentOutOfRangeException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.PvPToggleChatSystem/<>c__DisplayClass4_0& displayClass)
		this.randomLocalizationKeys = constant1
		EntityCommandBufferSafe postUpdateCommandBuffer = displayClass.postUpdateCommandBuffer
		this.postUpdateCommandBuffer = postUpdateCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.PvPToggleChatSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.randomLocalizationKeys = constant1
		EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer
		displayClass.postUpdateCommandBuffer = postUpdateCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.PvPToggleEvent pvPToggleEvent = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(entity, pvPToggleEvent) //(Entity& entity, PvPToggleEvent& evt)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.PvPToggleChatSystem componentSystem, ProjectM.Shared.Systems.PvPToggleChatSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PvPToggleChatSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents <>c__DisplayClass_HandleServantMissionStartedEvents = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents>()
		return


