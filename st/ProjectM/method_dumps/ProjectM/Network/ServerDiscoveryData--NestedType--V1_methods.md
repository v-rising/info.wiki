Type: V1


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServerDiscoveryData/V1
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()

		netBuffer.WriteFixedString512()
		System.UInt16 usersConnected = this.UsersConnected

		netBuffer.Write(usersConnected) //(UInt16 source)
		System.UInt16 usersConnectedMax = this.UsersConnectedMax

		netBuffer.Write(usersConnectedMax) //(UInt16 source)
		System.UInt16 usersTaken = this.UsersTaken

		netBuffer.Write(usersTaken) //(UInt16 source)
		System.Int32 inGameDay = this.InGameDay

		netBuffer.Write(inGameDay) //(Int32 source)
		System.Boolean hasUser = this.HasUser

		netBuffer.Write(hasUser) //(Boolean value)

		netBuffer.Write()
		System.Int32 1 = 1

		ProjectM.ServerGameBalanceSettings.Serialize()
		System.Boolean requiresPassword = this.RequiresPassword

		netBuffer.Write(requiresPassword) //(Boolean value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServerDiscoveryData/V1
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer, System.Byte version)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.GameVersion = int32

		Unity.Collections.FixedString512 fixedString512 = .ReadFixedString512()
		this.ServerName = constant3
		this.ServerName = 
		this.ServerName = constant3
		this.ServerName = 
		this.ServerName = constant3
		this.ServerName = 
		this.ServerName = constant3
		this.ServerName = 

		System.UInt16 uInt16 = netBuffer.ReadUInt16()
		this.UsersConnected = uInt16

		System.UInt16 uInt162 = netBuffer.ReadUInt16()
		this.UsersConnectedMax = uInt162

		System.UInt16 uInt163 = netBuffer.ReadUInt16()
		this.UsersTaken = uInt163

		System.Int32 int322 = netBuffer.ReadInt32()
		ulong local16 = 0
		this.InGameDay = local16

		System.Boolean boolean = netBuffer.ReadBoolean()
		ulong local19 = 0
		this.HasUser = local19

		System.Byte byte = netBuffer.ReadByte()
		System.Int64 local22 = 1
		this.ActivityLevel = local22
		System.Int32 1 = 1

		ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Deserialize()

		System.Boolean boolean2 = netBuffer.ReadBoolean()
		this.RequiresPassword = boolean2
		this.RequiresPassword = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServerDiscoveryData/V1
	System.String ToString()
		System.Int64 local1 = 7
		System.Object[] local2 = new System.Object[7]

		if (constant11 != 0)

		    if (constant11 == 0)
                goto INSN_184749D46
            endif
		endif
        
		local2[0] = constant11

		if (constant20 == 0)
            goto INSN_184749B4D
        endif

		if (constant20 == 0)
            goto INSN_184749D66
        endif

		INSN_184749B4D:
		local2[1] = constant20
		System.UInt16 usersConnected = this.UsersConnected

		if (usersConnected == constant30)
            goto INSN_184749BA9
        endif

		if (usersConnected == constant32)
            goto INSN_184749D86
        endif

		INSN_184749BA9:
		local2[2] = usersConnected
		System.UInt16 usersConnectedMax = this.UsersConnectedMax
		usersConnected = usersConnectedMax

		if (usersConnectedMax == constant37)
            goto INSN_184749C05
        endif

		if (usersConnectedMax == constant39)
            goto INSN_184749DA6
        endif

		INSN_184749C05:
		local2[3] = usersConnected
		System.UInt16 usersTaken = this.UsersTaken
		usersConnected = usersTaken

		if (usersTaken == constant44)
            goto INSN_184749C5B
        endif

		if (usersTaken == constant46)
            goto INSN_184749DC6
        endif

		INSN_184749C5B:
		local2[4] = usersConnected
		System.Int32 inGameDay = this.InGameDay

		if (inGameDay == 0)
            goto INSN_184749CAF
        endif

		if (inGameDay == 0)
            goto INSN_184749DE6
        endif

		INSN_184749CAF:
		local2[5] = inGameDay
		System.Boolean hasUser = this.HasUser

		if (hasUser == False)
            goto INSN_184749D0A
        endif

		if (hasUser == False)
            goto INSN_184749E06
        endif

		INSN_184749D0A:
		local2[6] = hasUser

		System.String string = System.String.Format("Name: {0} GameVersion: {1} UsersConnected: {2} UsersConnectedMax: {3} UsersTaken: {4} InGameDay: {5} HasUser: {6}", local2) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_184749D46:

		INSN_184749D66:

		INSN_184749D86:

		INSN_184749DA6:

		INSN_184749DC6:

		INSN_184749DE6:

		INSN_184749E06:


