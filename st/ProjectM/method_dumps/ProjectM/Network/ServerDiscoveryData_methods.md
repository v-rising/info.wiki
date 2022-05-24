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

		if (constant1 == 0)
		endif
        
		System.Object[] local1 = new System.Object[5]

		if (local1 == 0)
            goto INSN_1848C75C1
        endif

		if (local1 == 0)
            goto INSN_1848C7750
        endif

		INSN_1848C75C1:
		local1[0] = local1
		System.String address = this.Address

		if (address == 0)
            goto INSN_1848C75FE
        endif

		if (local1 == 0)
            goto INSN_1848C7770
        endif

		INSN_1848C75FE:
		local1[1] = address
		System.Int32 port = this.Port

		if (port == 0)
            goto INSN_1848C7658
        endif

		if (port == 0)
            goto INSN_1848C7790
        endif

		INSN_1848C7658:
		local1[2] = port
		System.Single latencySeconds = this.LatencySeconds

		if (port == 0)
            goto INSN_1848C76B6
        endif

		if (port == 0)
            goto INSN_1848C77B0
        endif

		INSN_1848C76B6:
		local1[3] = port

		if (port == 0)
            goto INSN_1848C7714
        endif

		if (port == 0)
            goto INSN_1848C77D0
        endif

		INSN_1848C7714:
		local1[4] = port

		System.String string = System.String.Format("HasData: {0} Address: {1} Port: {2} LatencySeconds: {3} Data: ({4})", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_1848C7750:

		INSN_1848C7770:

		INSN_1848C7790:

		INSN_1848C77B0:

		INSN_1848C77D0:


