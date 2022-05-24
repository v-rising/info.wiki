Type: ServerDebugViewData


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugViewData
	static ProjectM.ServerDebugViewData GetData(Unity.Entities.ComponentSystemBase systemBase)

		if (il2cppMethodInfo != 0)

		    System.Boolean boolean = il2cppMethodInfo.HasSingleton<ProjectM.ServerDebugViewData>()

		    if (boolean != False)

		        ProjectM.ServerDebugViewData singleton = .GetSingleton<ProjectM.ServerDebugViewData>()
		        System.Int32 entitiesEnabled = singleton.EntitiesEnabled
		        System.Double networkStatsTime = singleton.NetworkStatsTime
		        System.Int32 messagesMaxBytesSentPerSecond = singleton.MessagesMaxBytesSentPerSecond
		        System.Int32 packetsSentPerSecond = singleton.PacketsSentPerSecond
		        systemBase. = local8
		        systemBase.m_StatePtr = entitiesEnabled
		        systemBase. = networkStatsTime
		        systemBase. = messagesMaxBytesSentPerSecond
		        systemBase. = packetsSentPerSecond
		    else
		        System.Int32 80 = 80
		        systemBase. = 0
		        systemBase.m_StatePtr = 0
		        systemBase. = 0
		        systemBase. = 0
		        systemBase. = 0
		    endif
            
		    return systemBase


