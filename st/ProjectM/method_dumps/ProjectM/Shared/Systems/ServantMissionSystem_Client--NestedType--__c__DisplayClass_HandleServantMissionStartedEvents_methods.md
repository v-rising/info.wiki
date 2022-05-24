Type: <>c__DisplayClass_HandleServantMissionStartedEvents


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	System.Void OriginalLambdaBody(Unity.Entities.Entity& entity, ProjectM.Network.ServantMissionStartedEvent& evt)
		ulong local3 = 0
		ulong local4 = 0
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.ManagedDataRegistry managedDataRegistry = local4.ManagedDataRegistry

		System.Boolean boolean = .TryGet<ProjectM.ManagedMissionData>()

		if (boolean != False)
		      = local4.

		    System.String string = StunLocalization.Localization.Get()
		    StunLocalization.LocalizationKey lKey_MissionStarted = this.servantMissionSettings.LKey_MissionStarted
		    StunLocalization.LocalizedKeyValue[] local11 = new StunLocalization.LocalizedKeyValue[1]
		      = local4.

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    local11[0] = constant25
		    local11[0] = local15
		    local11[0] = local16
		    local11[0] = local17

		    System.Boolean boolean2 = .Set(lKey_MissionStarted, local11) //(LocalizationKey key, LocalizedKeyValue[] values)
		    EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer

		    ProjectM.ClientSystemChatUtils.AddLocalSystemMessage(postUpdateCommandBuffer, local3) //(EntityCommandBufferSafe commandBuffer, String message)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.ServantMissionSystem_Client/<>c__DisplayClass8_0& displayClass)
		this.<>4__this = constant1
		ProjectM.ServantMissionSettingsSingleton servantMissionSettings = displayClass.servantMissionSettings
		  = displayClass.
		  = displayClass.
		this.servantMissionSettings = servantMissionSettings
		  = displayClass.
		this. = 
		this. = servantMissionSettings
		EntityCommandBufferSafe postUpdateCommandBuffer = displayClass.postUpdateCommandBuffer
		this.postUpdateCommandBuffer = postUpdateCommandBuffer
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.ServantMissionSystem_Client/<>c__DisplayClass8_0& displayClass)
		displayClass.<>4__this = constant1
		ProjectM.ServantMissionSettingsSingleton servantMissionSettings = this.servantMissionSettings
		  = this.
		  = this.
		displayClass.servantMissionSettings = servantMissionSettings
		  = this.
		displayClass. = 
		displayClass. = servantMissionSettings
		EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer
		displayClass.postUpdateCommandBuffer = postUpdateCommandBuffer
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ServantMissionStartedEvent servantMissionStartedEvent = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(entity, servantMissionStartedEvent) //(Entity& entity, ServantMissionStartedEvent& evt)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.ServantMissionSystem_Client componentSystem, ProjectM.Shared.Systems.ServantMissionSystem_Client/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServantMissionSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents <>c__DisplayClass_HandleServantMissionStartedEvents = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents>()
		return


