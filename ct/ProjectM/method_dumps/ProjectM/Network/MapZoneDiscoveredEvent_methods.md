Type: MapZoneDiscoveredEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MapZoneDiscoveredEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		netBuffer.Write(local2) //(Int32 source)
		ulong local4 = 0

		[instruction error - managed method being called is null]

		netBuffer.Write(local4) //(Int32 source)
		  = this.

		netBuffer.Write(local4) //(Byte source)
		System.Boolean showDiscoveredAnnouncement = this.ShowDiscoveredAnnouncement

		netBuffer.Write(showDiscoveredAnnouncement) //(Boolean value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MapZoneDiscoveredEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()

		System.Int32 int322 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		this.ZoneId = local7

		System.Byte byte = netBuffer.ReadByte()
		this. = byte

		System.Boolean boolean = netBuffer.ReadBoolean()
		this.ShowDiscoveredAnnouncement = boolean
		return


