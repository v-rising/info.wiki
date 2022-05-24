Type: gameserveritem_t


	Generated Pseudocode:

	Declaring Type: Steamworks.gameserveritem_t
	System.String GetGameDescription()
		ulong local1 = 0

		System.Text.Encoding uTF8 = System.Text.Encoding.UTF8
		System.Byte[] m_szGameDescription = this.m_szGameDescription

		System.Int32 int32 = System.Array.IndexOf<System.Byte>()
		ulong local6 = 0

		System.String string = uTF8.GetString(m_szGameDescription, local6, int32) //(Byte[] bytes, Int32 index, Int32 count)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.gameserveritem_t
	System.String GetServerName()
		System.Byte[] m_szServerName = this.m_szServerName

		if ("{il2cpp array field local1->}" != 0)
		    ulong local2 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8
		    System.Byte[] m_szServerName2 = this.m_szServerName

		    System.Int32 int32 = System.Array.IndexOf<System.Byte>()
		    ulong local7 = 0

		    System.String string = uTF8.GetString(m_szServerName2, local7, int32) //(Byte[] bytes, Int32 index, Int32 count)
		    return string
		endif
        
		System.UInt32 m_unIP = this.m_NetAdr.m_unIP

		System.String string2 = Steamworks.servernetadr_t.ToString()
		return string2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.gameserveritem_t
	System.String GetGameTags()
		ulong local1 = 0

		System.Text.Encoding uTF8 = System.Text.Encoding.UTF8
		System.Byte[] m_szGameTags = this.m_szGameTags

		System.Int32 int32 = System.Array.IndexOf<System.Byte>()
		ulong local6 = 0

		System.String string = uTF8.GetString(m_szGameTags, local6, int32) //(Byte[] bytes, Int32 index, Int32 count)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.gameserveritem_t
	System.Void .ctor()

		base..ctor()
		return


