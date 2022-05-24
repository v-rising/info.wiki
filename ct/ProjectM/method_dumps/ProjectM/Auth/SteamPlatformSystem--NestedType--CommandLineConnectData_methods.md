Type: CommandLineConnectData


	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/CommandLineConnectData
	Stunlock.Network.ConnectAddress GetConnectAddressPreferSDR()

		if ("{il2cpp array field il2cppMethodInfo->}" != 4)
		    this.PrimaryAddress = constant3
		    this. = 
		    this. = 
		    return this
		endif
        
		this.PrimaryAddress = 
		this. = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/CommandLineConnectData
	System.String ToString()
		System.Object[] local1 = new System.Object[4]
		  = this.
		  = this.

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_181C1270F
            endif
		endif
        
		local1[0] = local1
		Stunlock.Network.ConnectAddress secondaryAddress = this.SecondaryAddress
		  = this.
		System.Byte byte0028 = this.SecondaryAddress.Address.bytes.byte0028

		if (local1 == 0)
            goto INSN_181C1261A
        endif

		if (local1 == 0)
            goto INSN_181C1272F
        endif

		INSN_181C1261A:
		local1[1] = local1
		System.UInt16 queryPort = this.QueryPort

		if (queryPort == constant29)
            goto INSN_181C12673
        endif

		if (queryPort == constant31)
            goto INSN_181C1274F
        endif

		INSN_181C12673:
		local1[2] = queryPort

		[instruction error - managed method being called is null]

		if (queryPort != constant37)
            goto INSN_181C126B0
        endif

		INSN_181C126B0:

		if ("Yes" == 0)
            goto INSN_181C126CD
        endif

		if (queryPort == constant41)
            goto INSN_181C1276F
        endif

		INSN_181C126CD:
		local1[3] = "Yes"

		System.String string = System.String.Format("PrimaryAddress: {0}, SecondaryAddress: {1}, QueryPort: {2}, Password: {3}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_181C1270F:

		INSN_181C1272F:

		INSN_181C1274F:

		INSN_181C1276F:


