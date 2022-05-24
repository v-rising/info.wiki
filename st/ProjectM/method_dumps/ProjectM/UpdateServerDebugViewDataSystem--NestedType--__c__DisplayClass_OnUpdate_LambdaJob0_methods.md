Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ServerDebugViewData& serverDebugViewData)
		ulong local3 = 0

		System.Double realtimeSinceStartupAsDouble = UnityEngine.Time.realtimeSinceStartupAsDouble
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local5 = 0
		serverDebugViewData.Fps = 
		. = 0

		System.Double realtimeSinceStartupAsDouble2 = UnityEngine.Time.realtimeSinceStartupAsDouble
		ProjectM.ServerSimulationSystemGroup serverSimulationSystemGroup = this.serverSimulationSystemGroup
		ProjectM.ServerInitializationSystemGroup serverInitializationSystemGroup = this.serverInitializationSystemGroup
		System.Single local9 =  * 1000
		serverDebugViewData.FrameTimeMs = local9
		 += 56

		System.Int32 int32 = .CalculateEntityCount()
		serverDebugViewData.EntitiesEnabled = int32
		 += 40

		System.Int32 int322 = .CalculateEntityCount()
		ProjectM.Network.SetupNetworkIdSystem networkedServerSystem = this.networkedServerSystem
		serverDebugViewData.EntitiesDisabled = int322

		System.Int32 length = .Length
		ProjectM.Network.SetupNetworkIdSystem networkedServerSystem2 = this.networkedServerSystem

		System.Int32 numOfFreeIds = networkedServerSystem2.NumOfFreeIds
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = this.serverBootstrapSystem
		length -= numOfFreeIds
		serverDebugViewData.NetworkedEntities = length

		Stunlock.Network.ServerTransportStats networkStats = serverBootstrapSystem.GetNetworkStats()
		serverDebugViewData.NetworkStatsTime = constant20
		System.Int32 bytesSentPerSecond = networkStats.BytesSentPerSecond
		serverDebugViewData.BytesSentPerSecond = bytesSentPerSecond
		System.Int32 bytesReceivedPerSecond = networkStats.BytesReceivedPerSecond
		serverDebugViewData.BytesReceivedPerSecond = bytesReceivedPerSecond
		System.Int32 messagesMaxBytesSentPerSecond = networkStats.MessagesMaxBytesSentPerSecond
		serverDebugViewData.MessagesMaxBytesSentPerSecond = messagesMaxBytesSentPerSecond
		System.Int32 messagesMaxBytesReceivedPerSecond = networkStats.MessagesMaxBytesReceivedPerSecond
		serverDebugViewData.MessagesMaxBytesReceivedPerSecond = messagesMaxBytesReceivedPerSecond
		System.Int32 messagesSentPerSecond = networkStats.MessagesSentPerSecond
		serverDebugViewData.MessagesSentPerSecond = messagesSentPerSecond
		System.Int32 messagesReceivedPerSecond = networkStats.MessagesReceivedPerSecond
		serverDebugViewData.MessagesReceivedPerSecond = messagesReceivedPerSecond
		System.Int32 packetsSentPerSecond = networkStats.PacketsSentPerSecond
		serverDebugViewData.PacketsSentPerSecond = packetsSentPerSecond
		System.Int32 packetsReceivedPerSecond = networkStats.PacketsReceivedPerSecond
		serverDebugViewData.PacketsReceivedPerSecond = packetsReceivedPerSecond
		 += 72

		System.Int32 int323 = .CalculateEntityCount()
		serverDebugViewData.AiEnabledCount = int323
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UpdateServerDebugViewDataSystem/<>c__DisplayClass8_0& displayClass)
		this.<>4__this = constant1
		ProjectM.ServerSimulationSystemGroup serverSimulationSystemGroup = displayClass.serverSimulationSystemGroup
		this.serverSimulationSystemGroup = serverSimulationSystemGroup
		ProjectM.ServerInitializationSystemGroup serverInitializationSystemGroup = displayClass.serverInitializationSystemGroup
		this.serverInitializationSystemGroup = serverInitializationSystemGroup
		ProjectM.Network.SetupNetworkIdSystem networkedServerSystem = displayClass.networkedServerSystem
		this.networkedServerSystem = networkedServerSystem
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = displayClass.serverBootstrapSystem
		this.serverBootstrapSystem = serverBootstrapSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UpdateServerDebugViewDataSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.<>4__this = constant1
		ProjectM.ServerSimulationSystemGroup serverSimulationSystemGroup = this.serverSimulationSystemGroup
		displayClass.serverSimulationSystemGroup = serverSimulationSystemGroup
		ProjectM.ServerInitializationSystemGroup serverInitializationSystemGroup = this.serverInitializationSystemGroup
		displayClass.serverInitializationSystemGroup = serverInitializationSystemGroup
		ProjectM.Network.SetupNetworkIdSystem networkedServerSystem = this.networkedServerSystem
		displayClass.networkedServerSystem = networkedServerSystem
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = this.serverBootstrapSystem
		displayClass.serverBootstrapSystem = serverBootstrapSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ServerDebugViewData serverDebugViewData = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UpdateServerDebugViewDataSystem componentSystem, ProjectM.UpdateServerDebugViewDataSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdateServerDebugViewDataSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


