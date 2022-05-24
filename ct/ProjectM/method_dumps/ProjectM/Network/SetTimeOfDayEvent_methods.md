Type: SetTimeOfDayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetTimeOfDayEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Int32 month = this.Month

		netBuffer.Write(month) //(Int32 source)
		System.Int32 int32 = this.Day

		netBuffer.Write(int32) //(Int32 source)
		System.Int32 hour = this.Hour

		netBuffer.Write(hour) //(Int32 source)
		System.Int32 minute = this.Minute

		netBuffer.Write(minute) //(Int32 source)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetTimeOfDayEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Year = int32

		System.Int32 int322 = netBuffer.ReadInt32()
		this.Month = int322

		System.Int32 int323 = netBuffer.ReadInt32()
		this.Day = int323

		System.Int32 int324 = netBuffer.ReadInt32()
		this.Hour = int324

		System.Int32 int325 = netBuffer.ReadInt32()
		this.Minute = int325

		System.Int32 int326 = netBuffer.ReadInt32()
		this.Type = int326
		return


