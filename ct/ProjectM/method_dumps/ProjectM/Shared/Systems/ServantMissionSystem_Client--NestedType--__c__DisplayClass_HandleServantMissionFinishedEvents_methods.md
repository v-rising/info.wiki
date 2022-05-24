Type: <>c__DisplayClass_HandleServantMissionFinishedEvents


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionFinishedEvents
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ServantMissionFinishedEvent& evt)
		ulong local3 = 0
		ulong local4 = 0
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.ManagedDataRegistry managedDataRegistry = local4.ManagedDataRegistry
		ProjectM.PrefabGUID missionId = evt.MissionId

		System.Boolean boolean = local4.TryGet<ProjectM.ManagedMissionData>(missionId, local4) //(PrefabGUID prefabGUID, T& component)

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 != False)

		        Unity.Core.TimeData time = .Time

		        if (constant21 <= 0)

		            Unity.Core.TimeData time2 = .Time

		            T item = .Item
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            if (evt.Success != False)
		            else
		                StunLocalization.LocalizationKey lKey_MissionFailed = this.servantMissionSettings.LKey_MissionFailed
		            endif
                    
		            StunLocalization.LocalizedKeyValue[] local19 = new StunLocalization.LocalizedKeyValue[2]

		            System.String string = .ToString()

		            StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		            local19[0] = constant36
		            local19[0] = local25
		            System.String format = localizedKeyValue.FloatValue.Format
		            local19[0] = format
		            local19[0] = local27
		              = local4.

		            StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		            local19[8] = constant42
		            local19[8] = local31
		            local19[8] = local32
		            local19[8] = local33

		            System.Boolean boolean3 = .Set(lKey_MissionFailed, local19) //(LocalizationKey key, LocalizedKeyValue[] values)
		            EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer

		            ProjectM.ClientSystemChatUtils.AddLocalSystemMessage()

		            .DestroyEntity(entity) //(Entity e)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionFinishedEvents
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.ServantMissionSystem_Client/<>c__DisplayClass8_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		  = displayClass.
		  = displayClass.
		this.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.ServantMissionSettingsSingleton servantMissionSettings = displayClass.servantMissionSettings
		this.servantMissionSettings = servantMissionSettings
		  = displayClass.
		this. = 
		this. = servantMissionSettings
		EntityCommandBufferSafe postUpdateCommandBuffer = displayClass.postUpdateCommandBuffer
		this.postUpdateCommandBuffer = postUpdateCommandBuffer
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionFinishedEvents
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.ServantMissionSystem_Client/<>c__DisplayClass8_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = this.networkIdToEntityMap
		  = this.
		  = this.
		displayClass.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.ServantMissionSettingsSingleton servantMissionSettings = this.servantMissionSettings
		displayClass.servantMissionSettings = servantMissionSettings
		  = this.
		displayClass. = 
		displayClass. = servantMissionSettings
		EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer
		displayClass.postUpdateCommandBuffer = postUpdateCommandBuffer
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionFinishedEvents
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionFinishedEvents/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionFinishedEvents
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionFinishedEvents/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ServantMissionFinishedEvent servantMissionFinishedEvent = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionFinishedEvents
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.ServantMissionSystem_Client componentSystem, ProjectM.Shared.Systems.ServantMissionSystem_Client/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServantMissionSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantCoffinstation> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ServantCoffinstation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ServantCoffinstation_0 = constant10
		this._ComponentDataFromEntity_ServantCoffinstation_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionFinishedEvents
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionFinishedEvents <>c__DisplayClass_HandleServantMissionFinishedEvents = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionFinishedEvents>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.ServantMissionSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionFinishedEvents>()
		return


