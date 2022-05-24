Type: ThreadSafeEncoding


	Generated Pseudocode:

	Declaring Type: FMOD.StringHelper/ThreadSafeEncoding
	System.Boolean InUse()
		System.Boolean inUse = this.inUse
		return inUse



	Generated Pseudocode:

	Declaring Type: FMOD.StringHelper/ThreadSafeEncoding
	System.Void SetInUse()
		this.inUse = True
		return



	Generated Pseudocode:

	Declaring Type: FMOD.StringHelper/ThreadSafeEncoding
	System.Int32 roundUpPowerTwo(System.Int32 number)
		System.Int64 local2 = 1
		local2 += local2

		if (local2 > number)
		    return local2



	Generated Pseudocode:

	Declaring Type: FMOD.StringHelper/ThreadSafeEncoding
	System.Byte[] byteFromStringUTF8(System.String s)

		if (s != 0)
		    System.Text.UTF8Encoding encoding = this.encoding
		    System.Int32 m_stringLength = s.m_stringLength

		    System.Int32 maxByteCount = encoding.GetMaxByteCount(m_stringLength) //(Int32 charCount)
		    System.Byte[] encodedBuffer = this.encodedBuffer
		    maxByteCount += 1

		    if (maxByteCount > encodedBuffer.Length)
		        System.Text.UTF8Encoding encoding2 = this.encoding

		        System.Int32 byteCount = encoding2.GetByteCount(s) //(String chars)
		        System.Byte[] encodedBuffer2 = this.encodedBuffer
		        byteCount += 1

		        if (byteCount > encodedBuffer2.Length)
		            System.Int64 local9 = 1
		            local9 += local9

		            if (local9 > byteCount)
		                System.Byte[] local10 = new System.Byte[1]
		                this.encodedBuffer = local10
		            endif
                    
		            System.Text.UTF8Encoding encoding3 = this.encoding
		            System.Byte[] encodedBuffer3 = this.encodedBuffer
		            ulong local13 = 0
		            System.Int32 m_stringLength2 = s.m_stringLength

		            System.Int32 bytes = encoding3.GetBytes(s, local13, m_stringLength2, encodedBuffer3, local16) //(String s, Int32 charIndex, Int32 charCount, Byte[] bytes, Int32 byteIndex)
		            System.Byte[] encodedBuffer4 = this.encodedBuffer
		            bytes. = 0
		            System.Byte[] encodedBuffer5 = this.encodedBuffer
		            return encodedBuffer5
		        endif
                
		        ulong local20 = 0
		        return local20
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: FMOD.StringHelper/ThreadSafeEncoding
	System.IntPtr intptrFromStringUTF8(System.String s)

		if (s != 0)

		    System.Byte[] byteArray = this.byteFromStringUTF8(s) //(String s)
		    System.Int32 3 = 3

		    System.Runtime.InteropServices.GCHandle gCHandle = System.Runtime.InteropServices.GCHandle.Alloc(byteArray, 3) //(Object value, GCHandleType type)
		    this.gcHandle = gCHandle

		    System.IntPtr intPtr = .AddrOfPinnedObject()
		    return intPtr
		endif
        
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: FMOD.StringHelper/ThreadSafeEncoding
	System.String stringFromNative(System.IntPtr nativePtr)
		ulong local3 = 0

		System.Boolean boolean = nativePtr.Equals(local3) //(Object obj)

		if (boolean == False)
		    ulong local5 = 0

		    System.Byte byte = System.Runtime.InteropServices.Marshal.ReadByte(nativePtr, local5) //(IntPtr ptr, Int32 ofs)

		    if (byte != constant14)
		        local5 += 1
		    endif
            

		    if (local5 == 0)
                goto INSN_18456966E
            endif
		    System.Byte[] encodedBuffer = this.encodedBuffer
		    System.Int64 local9 = 1

		    if (local5 <= encodedBuffer.Length)
                goto INSN_184569529
            endif
		    local9 += local9

		    if (local9 <= local5)
                goto INSN_184569507
            endif
		    System.Byte[] local10 = new System.Byte[1]
		    this.encodedBuffer = local10

		    INSN_184569529:
		    System.Byte[] encodedBuffer2 = this.encodedBuffer
		    ulong local13 = 0

		    System.Runtime.InteropServices.Marshal.Copy(nativePtr, encodedBuffer2, local13, local5) //(IntPtr source, Byte[] destination, Int32 startIndex, Int32 length)
		    System.Text.UTF8Encoding encoding = this.encoding

		    System.Int32 maxCharCount = encoding.GetMaxCharCount(local5) //(Int32 byteCount)
		    System.Char[] decodedBuffer = this.decodedBuffer

		    if (maxCharCount <= decodedBuffer.Length)
                goto INSN_184569604
            endif
		    System.Text.UTF8Encoding encoding2 = this.encoding
		    System.Byte[] encodedBuffer3 = this.encodedBuffer
		    ulong local19 = 0

		    System.Int32 charCount = encoding2.GetCharCount(encodedBuffer3, local19, local5) //(Byte[] bytes, Int32 index, Int32 count)
		    System.Char[] decodedBuffer2 = this.decodedBuffer

		    if (charCount <= decodedBuffer2.Length)
                goto INSN_184569604
            endif
		    local9 += local9

		    if (local9 <= charCount)
                goto INSN_1845695E0
            endif
		    System.Char[] local23 = new System.Char[1]
		    this.decodedBuffer = local23

		    INSN_184569604:
		    System.Text.UTF8Encoding encoding3 = this.encoding
		    System.Char[] decodedBuffer3 = this.decodedBuffer
		    ulong local26 = 0
		    System.Byte[] encodedBuffer4 = this.encodedBuffer

		    System.Int32 chars = encoding3.GetChars(encodedBuffer4, local26, local5, decodedBuffer3, local28) //(Byte[] bytes, Int32 byteIndex, Int32 byteCount, Char[] chars, Int32 charIndex)
		    System.Char[] decodedBuffer4 = this.decodedBuffer
		    ulong local32 = 0
		    ulong local34 = 0

		    System.String string = local34.CreateString(decodedBuffer4, local32, chars) //(Char[] val, Int32 startIndex, Int32 length)
		    return string
		endif
        
		return ""
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: FMOD.StringHelper/ThreadSafeEncoding
	System.Void Dispose()
		ulong local2 = 0

		[instruction error - managed method being called is null]

		if (StringHelper != 0)

		    .Free()
		endif
        
		  = .

		System.Threading.Monitor.Enter()
		this.inUse = False

		if ( == 0)
            goto INSN_184569138
        endif

		System.Threading.Monitor.Exit()

		INSN_184569138:

		if (constant15 != 0)
            goto INSN_184569145
        endif
		return

		INSN_184569145:



	Generated Pseudocode:

	Declaring Type: FMOD.StringHelper/ThreadSafeEncoding
	System.Void .ctor()
		System.Text.UTF8Encoding uTF8Encoding = new System.Text.UTF8Encoding()

		uTF8Encoding..ctor()
		this.encoding = uTF8Encoding
		System.Byte[] local3 = new System.Byte[128]
		this.encodedBuffer = local3
		System.Char[] local4 = new System.Char[128]
		this.decodedBuffer = local4

		base..ctor()
		return


