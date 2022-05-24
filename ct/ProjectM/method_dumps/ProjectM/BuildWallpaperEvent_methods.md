Type: BuildWallpaperEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.BuildWallpaperEvent
	ProjectM.Network.NetworkId ProjectM.Network.INetworkEventWithTarget.get_Target()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.BuildWallpaperEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		netBuffer.Write()

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuildWallpaperEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Target = networkId

		System.Int32 int32 = netBuffer.ReadInt32()
		this.NewParentBlueprint = int32

		System.Byte byte = netBuffer.ReadByte()
		this.Orientation = byte
		return


