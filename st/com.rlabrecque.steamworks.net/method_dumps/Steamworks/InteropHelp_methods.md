Type: InteropHelp


	Generated Pseudocode:

	Declaring Type: Steamworks.InteropHelp
	static System.Void TestIfPlatformSupported()



	Generated Pseudocode:

	Declaring Type: Steamworks.InteropHelp
	static System.Void TestIfAvailableClient()
		ulong local1 = 0
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		System.Boolean boolean = m_pSteamClient.Equals(local1) //(Object obj)

		if (boolean != False)
		    ulong local4 = 0

		    System.Boolean boolean2 = Steamworks.CSteamAPIContext.Init()

		    if (boolean2 == False)
                goto INSN_183755AFB
            endif
		endif
        
		return

		INSN_183755AFB:
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor("Steamworks is not initialized.") //(String message)



	Generated Pseudocode:

	Declaring Type: Steamworks.InteropHelp
	static System.Void TestIfAvailableGameServer()
		ulong local1 = 0
		System.IntPtr m_pSteamClient = Steamworks.CSteamGameServerAPIContext.m_pSteamClient

		System.Boolean boolean = m_pSteamClient.Equals(local1) //(Object obj)

		if (boolean != False)
		    ulong local4 = 0

		    System.Boolean boolean2 = Steamworks.CSteamGameServerAPIContext.Init()

		    if (boolean2 == False)
                goto INSN_183755BBB
            endif
		endif
        
		return

		INSN_183755BBB:
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor("Steamworks GameServer is not initialized.") //(String message)



	Generated Pseudocode:

	Declaring Type: Steamworks.InteropHelp
	static System.String PtrToStringUTF8(System.IntPtr nativeUtf8)
		ulong local2 = 0

		System.Boolean boolean = nativeUtf8.Equals(local2) //(Object obj)

		if (boolean == False)
		    ulong local4 = 0

		    System.Byte byte = System.Runtime.InteropServices.Marshal.ReadByte(nativeUtf8, local4) //(IntPtr ptr, Int32 ofs)

		    if (byte != constant13)
		        local4 += 1
		    endif
            

		    if (local4 == 0)
                goto INSN_183755A5B
            endif
		    System.Byte[] local7 = new System.Byte[local4]
		    System.Int32 length = local7.Length
		    ulong local9 = 0

		    System.Runtime.InteropServices.Marshal.Copy(nativeUtf8, local7, local9, length) //(IntPtr source, Byte[] destination, Int32 startIndex, Int32 length)
		    ulong local11 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		    System.Int32 maxCharCount = uTF8.GetMaxCharCount()
		    return maxCharCount

		    INSN_183755A5B:
		    System.String empty = System.String.Empty
		    return empty
		endif
        
		ulong local15 = 0
		return local15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.InteropHelp
	static System.String ByteArrayToStringUTF8(System.Byte[] buffer)
		ulong local1 = 0
		System.Int32 length = buffer.Length

		while (local1 < length)

		    if ( != 0)
		        local1 += 1
		    endwhile
            
		    ulong local3 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8
		    ulong local5 = 0

		    System.String string = uTF8.GetString(buffer, local5, local1) //(Byte[] bytes, Int32 index, Int32 count)
		    return string
		    throw new System.NullReferenceException()


