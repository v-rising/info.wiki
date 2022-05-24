Type: StructData


	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodUnitSetting/StructData
	static System.Void Serialize(ProjectM.VBloodUnitSetting/StructData& settings, Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Byte unitLevel = settings.UnitLevel

		netBuffer.Write(unitLevel) //(Byte source)
		System.Boolean defaultUnlocked = settings.DefaultUnlocked

		netBuffer.Write(defaultUnlocked) //(Boolean value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodUnitSetting/StructData
	static ProjectM.VBloodUnitSetting/StructData Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()

		System.Byte byte = netBuffer.ReadByte()

		System.Boolean boolean = netBuffer.ReadBoolean()
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodUnitSetting/StructData
	System.Void ClampValues()
		System.Byte unitLevel = this.UnitLevel

		if (unitLevel > constant1)
		    this.UnitLevel = 100
		    return
		endif
        

		if (unitLevel < constant3)
		    this.UnitLevel = 1
		    return


