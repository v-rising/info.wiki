Type: NetOutgoingMessage


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetOutgoingMessage
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetOutgoingMessage
	System.Void Reset()
		ulong local1 = 0
		this.m_messageType = 128
		this.m_bitLength = local1
		this.m_fragmentGroup = local1
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetOutgoingMessage
	System.Int32 Encode(System.Byte[] intoBuffer, System.Int32 ptr, System.Int32 sequenceNumber)
		Lidgren.Network.NetMessageType m_messageType = this.m_messageType
		ptr. = m_messageType
		System.Int32 local5 = ptr + 1
		System.Boolean local6 = this.m_fragmentGroup != 0
		sequenceNumber += sequenceNumber
		ptr += 2
		local5. = local6
		System.Int32 local7 = ptr + 1
		sequenceNumber = ptr
		sequenceNumber. = sequenceNumber
		System.Int32 m_bitLength = this.m_bitLength
		System.Int32 length = intoBuffer.Length

		if (this.m_fragmentGroup != 0)
		    intoBuffer[0] = m_bitLength
		    System.Int32 m_bitLength2 = this.m_bitLength
		    local7 += 1
		    intoBuffer[0] = m_bitLength2
		    System.Int32 m_fragmentChunkByteSize = this.m_fragmentChunkByteSize
		    System.Int32 m_fragmentChunkNumber = this.m_fragmentChunkNumber
		    System.Int32 m_fragmentGroupTotalBits = this.m_fragmentGroupTotalBits
		    System.Int32 m_fragmentGroup = this.m_fragmentGroup

		    System.Int32 int32 = Lidgren.Network.NetFragmentationHelper.WriteHeader(intoBuffer, ptr, m_fragmentGroup, m_fragmentGroupTotalBits, m_fragmentChunkByteSize, m_fragmentChunkNumber) //(Byte[] destination, Int32 ptr, Int32 group, Int32 totalBits, Int32 chunkByteSize, Int32 chunkNumber)
		    System.Int32 m_bitLength3 = this.m_bitLength
		    sequenceNumber = int32
		    m_bitLength3 += 18446744073709551600
		    int32 -= local7
		    intoBuffer[0] = int32
		    intoBuffer[0] = int32
		    System.Int32 m_bitLength4 = this.m_bitLength

		    System.Int32 int322 = Lidgren.Network.NetUtility.BytesToHoldBits(m_bitLength4) //(Int32 numBits)
		    m_bitLength4 = int322

		    if (int322 <= 0)
                goto INSN_1839890D0
            endif
		else
		    System.Int32 local22 = local7 + 1
		    intoBuffer[0] = m_bitLength
		    System.Int32 local23 = local22 + 1
		    System.Int32 m_bitLength5 = this.m_bitLength
		    local22. = m_bitLength5
		    System.Int32 m_bitLength6 = this.m_bitLength

		    System.Int32 int323 = Lidgren.Network.NetUtility.BytesToHoldBits(m_bitLength6) //(Int32 numBits)
		    m_bitLength6 = int323

		    if (int323 <= 0)
                goto INSN_1839890D0
            endif
		    ulong local28 = 0
		endif
        
		System.Byte[] m_data = this.m_data
		sequenceNumber = local23

		System.Buffer.BlockCopy(m_data, local28, intoBuffer, sequenceNumber, m_bitLength6) //(Array src, Int32 srcOffset, Array dst, Int32 dstOffset, Int32 count)
		local23 += m_bitLength6

		INSN_1839890D0:
		int323 = local23
		return int323
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetOutgoingMessage
	System.Int32 GetEncodedSize()
		System.Int64 local1 = 5
		System.Int32 m_fragmentGroup = this.m_fragmentGroup

		if (m_fragmentGroup != 0)
		    System.Int32 m_fragmentGroupTotalBits = this.m_fragmentGroupTotalBits
		    System.Int32 m_fragmentChunkNumber = this.m_fragmentChunkNumber
		    System.Int32 m_fragmentChunkByteSize = this.m_fragmentChunkByteSize
		    local1 += m_fragmentGroupTotalBits

		    System.Int32 fragmentationHeaderSize = Lidgren.Network.NetFragmentationHelper.GetFragmentationHeaderSize(m_fragmentGroup, local1, m_fragmentChunkByteSize, m_fragmentChunkNumber) //(Int32 groupId, Int32 totalBytes, Int32 chunkByteSize, Int32 numChunks)
		endif
        
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 7
		m_bitLength += local1
		return m_bitLength



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetOutgoingMessage
	System.Boolean Encrypt(Lidgren.Network.NetEncryption encryption)

		System.Boolean boolean = encryption.Encrypt(this) //(NetOutgoingMessage msg)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetOutgoingMessage
	System.String ToString()

		if (this.m_isSent == False)
		    System.Int32 m_bitLength = this.m_bitLength
		    m_bitLength += 7

		    System.String string = .ToString()

		    System.String string2 = System.String.Concat("[NetOutgoingMessage ", string, " bytes]") //(String str0, String str1, String str2)
		    return string2
		endif
        
		System.Int64 local7 = 5
		System.String[] local8 = new System.String[5]

		if ("[NetOutgoingMessage " == 0)
            goto INSN_183989302
        endif

		if ("[NetOutgoingMessage " == 0)
            goto INSN_18398949B
        endif

		INSN_183989302:
		local8[0] = "[NetOutgoingMessage "
		local9 = m_messageType

		System.String string3 = local9.ToString()
		local11 = local9
		this.m_messageType = local11

		if (string3 == 0)
            goto INSN_18398937E
        endif

		if (constant26 == 0)
            goto INSN_1839894BB
        endif

		INSN_18398937E:
		local8[1] = string3

		if (" " == 0)
            goto INSN_1839893C2
        endif

		if (" " == 0)
            goto INSN_1839894DB
        endif

		INSN_1839893C2:
		local8[2] = " "
		System.Int32 m_bitLength2 = this.m_bitLength
		m_bitLength2 += 7

		System.String string4 = .ToString()

		if (string4 == 0)
            goto INSN_183989414
        endif

		if (string4 == 0)
            goto INSN_1839894FB
        endif

		INSN_183989414:
		local8[3] = string4

		if (" bytes]" == 0)
            goto INSN_183989458
        endif

		if (" bytes]" == 0)
            goto INSN_18398951B
        endif

		INSN_183989458:
		local8[4] = " bytes]"

		System.String string5 = System.String.Concat(local8) //(String[] values)
		return string5
		throw new System.NullReferenceException()

		INSN_18398949B:

		INSN_1839894BB:

		INSN_1839894DB:

		INSN_1839894FB:

		INSN_18398951B:


