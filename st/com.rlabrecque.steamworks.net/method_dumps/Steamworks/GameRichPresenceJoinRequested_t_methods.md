Type: GameRichPresenceJoinRequested_t


	Generated Pseudocode:

	Declaring Type: Steamworks.GameRichPresenceJoinRequested_t
	System.String get_m_rgchConnect()
		System.Byte[] m_rgchConnect_ = this.m_rgchConnect_
		ulong local2 = 0
		System.Int32 length = m_rgchConnect_.Length

		while (local2 < length)

		    if ( != 0)
		        local2 += 1
		    endwhile
            
		    ulong local4 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8
		    ulong local6 = 0

		    System.String string = uTF8.GetString(m_rgchConnect_, local6, local2) //(Byte[] bytes, Int32 index, Int32 count)
		    return string
		    throw new System.NullReferenceException()


