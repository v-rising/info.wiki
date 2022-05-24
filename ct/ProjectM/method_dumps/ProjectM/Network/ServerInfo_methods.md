Type: ServerInfo


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServerInfo
	static System.Boolean TryCreate(System.String ip, System.Int32 port, ProjectM.Network.ServerInfo& output)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = System.Net.IPAddress.TryParse()

		if (boolean != False)
            goto INSN_1821220AF
        endif
		ulong local6 = 0
		output.IPEndPoint = local6
		return local6

		INSN_1821220AF:
		System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()

		iPEndPoint..ctor()
		output.IPEndPoint = iPEndPoint
		return True


