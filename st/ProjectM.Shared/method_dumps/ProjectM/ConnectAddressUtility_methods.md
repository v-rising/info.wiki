Type: ConnectAddressUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.ConnectAddressUtility
	static Stunlock.Network.ConnectAddress CreateIPv4(System.String address, System.UInt16 port)
		ulong local2 = 0

		ProjectM.EditorSettings editorSettings = ProjectM.SettingsManager.EditorSettings
		ulong local4 = 0

		if (editorSettings.UseLidgrenNetwork == local4)

		    Stunlock.Network.ConnectAddress connectAddress = Stunlock.Network.ConnectAddress.CreateSteamIPv4()
		else

		    Stunlock.Network.ConnectAddress connectAddress2 = Stunlock.Network.ConnectAddress.CreateLidgrenIPv4()
		endif
        
		  = connectAddress2.
		address. = constant3
		System.Byte byte0028 = connectAddress2.Address.bytes.byte0028
		address.m_stringLength = 
		address. = byte0028
		return address
		throw new System.NullReferenceException()


