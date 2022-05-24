Type: ServerDiscoveryData


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServerDiscoveryData
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write({'6' (constant value of type System.Byte)}) //(Byte source)

		.Serialize(netBuffer) //(NetBufferOut& netBuffer)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServerDiscoveryData
	static System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.ServerDiscoveryData& server)

		System.Byte byte = netBuffer.ReadByte()
		System.Byte local5 = byte - 1

		if (local5 > constant7)

		    System.String string = System.String.Format("Got a invalid server discovery version: {0}", byte) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        

		.Deserialize(netBuffer, byte) //(NetBufferIn& netBuffer, Byte version)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServerDiscoveryData
	System.String ToString()
		System.Object[] local1 = new System.Object[5]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_182120FB0
            endif
		endif
        
		local1[0] = local1
		System.String address = this.Address

		if (address == 0)
            goto INSN_182120E5E
        endif

		if (local1 == 0)
            goto INSN_182120FD0
        endif

		INSN_182120E5E:
		local1[1] = address
		System.Int32 port = this.Port

		if (port == 0)
            goto INSN_182120EB8
        endif

		if (port == 0)
            goto INSN_182120FF0
        endif

		INSN_182120EB8:
		local1[2] = port
		System.Single latencySeconds = this.LatencySeconds

		if (port == 0)
            goto INSN_182120F16
        endif

		if (port == 0)
            goto INSN_182121010
        endif

		INSN_182120F16:
		local1[3] = port

		if (port == 0)
            goto INSN_182120F74
        endif

		if (port == 0)
            goto INSN_182121030
        endif

		INSN_182120F74:
		local1[4] = port

		System.String string = System.String.Format("HasData: {0} Address: {1} Port: {2} LatencySeconds: {3} Data: ({4})", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_182120FB0:

		INSN_182120FD0:

		INSN_182120FF0:

		INSN_182121010:

		INSN_182121030:


