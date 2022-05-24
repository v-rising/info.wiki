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
                goto INSN_181BFD676
            endif
		endif
        
		local2[0] = constant11

		if (constant20 == 0)
            goto INSN_181BFD47D
        endif

		if (constant20 == 0)
            goto INSN_181BFD696
        endif

		INSN_181BFD47D:
		local2[1] = constant20
		System.UInt16 usersConnected = this.UsersConnected

		if (usersConnected == constant30)
            goto INSN_181BFD4D9
        endif

		if (usersConnected == constant32)
            goto INSN_181BFD6B6
        endif

		INSN_181BFD4D9:
		local2[2] = usersConnected
		System.UInt16 usersConnectedMax = this.UsersConnectedMax
		usersConnected = usersConnectedMax

		if (usersConnectedMax == constant37)
            goto INSN_181BFD535
        endif

		if (usersConnectedMax == constant39)
            goto INSN_181BFD6D6
        endif

		INSN_181BFD535:
		local2[3] = usersConnected
		System.UInt16 usersTaken = this.UsersTaken
		usersConnected = usersTaken

		if (usersTaken == constant44)
            goto INSN_181BFD58B
        endif

		if (usersTaken == constant46)
            goto INSN_181BFD6F6
        endif

		INSN_181BFD58B:
		local2[4] = usersConnected
		System.Int32 inGameDay = this.InGameDay

		if (inGameDay == 0)
            goto INSN_181BFD5DF
        endif

		if (inGameDay == 0)
            goto INSN_181BFD716
        endif

		INSN_181BFD5DF:
		local2[5] = inGameDay
		System.Boolean hasUser = this.HasUser

		if (hasUser == False)
            goto INSN_181BFD63A
        endif

		if (hasUser == False)
            goto INSN_181BFD736
        endif

		INSN_181BFD63A:
		local2[6] = hasUser

		System.String string = System.String.Format("Name: {0} GameVersion: {1} UsersConnected: {2} UsersConnectedMax: {3} UsersTaken: {4} InGameDay: {5} HasUser: {6}", local2) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_181BFD676:

		INSN_181BFD696:

		INSN_181BFD6B6:

		INSN_181BFD6D6:

		INSN_181BFD6F6:

		INSN_181BFD716:

		INSN_181BFD736:


