Type: SocketNetworking


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/SocketNetworking
	static System.Void SocketNetworkingServer_GetQuickConnectionStatus(Stunlock.Network.Steam.Wrapper.SteamNetConnectionID connectionId, Stunlock.Network.Steam.Wrapper.QuickConnectionStatus& connectionStatus)
		System.UInt32 local2 = connectionId.ID
		System.Single inBytesPerSec = connectionStatus.InBytesPerSec
		System.Single inPacketsPerSec = connectionStatus.InPacketsPerSec
		ulong local11 = 0
		System.Boolean local12 =  != 0
		connectionStatus.ConnectionState = inPacketsPerSec
		connectionStatus.OutPacketsPerSec = inPacketsPerSec
		connectionStatus.SendRate = inBytesPerSec
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/SocketNetworking
	static System.Void SocketNetworkingClient_GetQuickConnectionStatus(Stunlock.Network.Steam.Wrapper.SteamNetConnectionID connectionId, Stunlock.Network.Steam.Wrapper.QuickConnectionStatus& connectionStatus)
		System.UInt32 local2 = connectionId.ID
		System.Single inBytesPerSec = connectionStatus.InBytesPerSec
		System.Single inPacketsPerSec = connectionStatus.InPacketsPerSec
		ulong local11 = 0
		System.Boolean local12 =  != 0
		connectionStatus.ConnectionState = inPacketsPerSec
		connectionStatus.OutPacketsPerSec = inPacketsPerSec
		connectionStatus.SendRate = inBytesPerSec
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/SocketNetworking
	static System.Int32 SocketNetworkingServer_ReceiveMessagesOnConnection(Stunlock.Network.Steam.Wrapper.SteamNetConnectionID connectionID, System.Int32 maxMessageCount, Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate newMessageCallback)
		System.UInt32 local3 = connectionID.ID
		. = 20
		. = 50

		System.ComponentModel.IExtenderProvider[] extenderProviders = local3.GetExtenderProviders()
		return extenderProviders



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/SocketNetworking
	static System.Int32 SocketNetworkingClient_ReceiveMessagesOnConnection(Stunlock.Network.Steam.Wrapper.SteamNetConnectionID connectionID, System.Int32 maxMessageCount, Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate newMessageCallback)
		System.UInt32 local3 = connectionID.ID
		. = 20
		. = 50

		System.ComponentModel.IExtenderProvider[] extenderProviders = local3.GetExtenderProviders()
		return extenderProviders



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/SocketNetworking
	static Steamworks.EResult SocketNetworkingServer_SendMessageToConnection(Stunlock.Network.Steam.Wrapper.SteamNetConnectionID connection, System.IntPtr messageData, System.UInt32 byteCount, Stunlock.Network.Steam.Wrapper.SteamNetworkingSendType sendType)
		System.Int32 local4 = sendType.value__
		System.UInt32 local5 = connection.ID
		. = 20
		. = 46
		return constant4



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/SocketNetworking
	static Steamworks.EResult SocketNetworkingClient_SendMessageToConnection(Stunlock.Network.Steam.Wrapper.SteamNetConnectionID connection, System.IntPtr messageData, System.UInt32 byteCount, Stunlock.Network.Steam.Wrapper.SteamNetworkingSendType sendType)
		System.Int32 local4 = sendType.value__
		System.UInt32 local5 = connection.ID
		. = 20
		. = 46
		return constant4


