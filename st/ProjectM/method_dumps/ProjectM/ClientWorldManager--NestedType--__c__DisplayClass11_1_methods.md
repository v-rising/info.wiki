Type: <>c__DisplayClass11_1


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager/<>c__DisplayClass11_1
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager/<>c__DisplayClass11_1
	System.Void <BeginCreateClientWorlds>b__0(System.Boolean success, Steamworks.EResult result, System.Byte[] authSesionTicket, Steamworks.CSteamID userId)

		if (success != False)
		    Unity.Entities.World clientWorld = this.clientWorld

		    ProjectM.ClientBootstrapSystem existingSystem = clientWorld.GetExistingSystem<ProjectM.ClientBootstrapSystem>()
		    ProjectM.ClientWorldManager/<>c__DisplayClass11_0 cS$<>8__locals1 = this.CS$<>8__locals1
		    Stunlock.Network.ConnectAddress connectAddress = cS$<>8__locals1.connectAddress
		      = cS$<>8__locals1.
		    System.Byte byte0028 = cS$<>8__locals1.connectAddress.Address.bytes.byte0028
		    System.String password = cS$<>8__locals1.password

		    existingSystem.Connect()
		endif
        
		return
		throw new System.NullReferenceException()


