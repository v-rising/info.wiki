Type: ServerInfo


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServerInfo
	static System.Boolean TryCreate(System.String ip, System.Int32 port, ProjectM.Network.ServerInfo& output)

		System.Boolean boolean = System.Net.IPAddress.TryParse()

		if (boolean == False)
		    ulong local6 = 0
		    output.IPEndPoint = local6
		    return local6
		endif
        
		System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()

		iPEndPoint..ctor()
		output.IPEndPoint = iPEndPoint
		return True


