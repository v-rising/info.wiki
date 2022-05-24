Type: UTF8StringHandle


	Generated Pseudocode:

	Declaring Type: Steamworks.InteropHelp/UTF8StringHandle
	System.Void .ctor(System.String str)

		base..ctor(True) //(Boolean ownsHandle)

		if (str != 0)
		    ulong local3 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		    System.Int32 byteCount = uTF8.GetByteCount(str) //(String s)
		    System.Int32 local6 = byteCount + 1
		    System.Byte[] local7 = new System.Byte[local6]
		    ulong local8 = 0

		    System.Text.Encoding uTF82 = System.Text.Encoding.UTF8
		    ulong local10 = 0
		    System.Int32 m_stringLength = str.m_stringLength

		    System.Int32 bytes = uTF82.GetBytes(str, local10, m_stringLength, local7, local13) //(String s, Int32 charIndex, Int32 charCount, Byte[] bytes, Int32 byteIndex)
		    System.Int32 length = local7.Length

		    System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(length) //(Int32 cb)
		    System.Int32 length2 = local7.Length
		    ulong local19 = 0

		    System.Runtime.InteropServices.Marshal.Copy(local7, local19, intPtr, length2) //(Byte[] source, Int32 startIndex, IntPtr destination, Int32 length)
		    this.handle = intPtr
		    return
		endif
        
		this.handle = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.InteropHelp/UTF8StringHandle
	System.Boolean ReleaseHandle()

		System.Boolean isInvalid = this.IsInvalid

		if (isInvalid == False)
		    System.IntPtr handle = this.handle

		    System.Runtime.InteropServices.Marshal.FreeHGlobal(handle) //(IntPtr hglobal)
		endif
        
		return True


