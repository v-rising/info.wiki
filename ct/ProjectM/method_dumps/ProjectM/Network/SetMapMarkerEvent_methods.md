Type: SetMapMarkerEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetMapMarkerEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetMapMarkerEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()
		return


