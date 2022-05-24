Type: BannedEvent_Reponse


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.BannedEvent_Reponse
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		ulong local3 = 0

		if (local3 < constant6)

		    System.UInt64 item = this.Item

		    netBuffer.Write(item) //(UInt64 source)
		    local3 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.BannedEvent_Reponse
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()

		if (int32 > 0)

		    System.UInt64 uInt64 = netBuffer.ReadUInt64()

		    this.Add()

		    if (int32 == 0)
		    endif
            
		    return


