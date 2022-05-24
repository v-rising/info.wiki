Type: BecomeObserverEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.BecomeObserverEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.BecomeObserverEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Mode = int32
		return


