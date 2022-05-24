Type: NetFragmentationHelper


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetFragmentationHelper
	static System.Int32 WriteHeader(System.Byte[] destination, System.Int32 ptr, System.Int32 group, System.Int32 totalBits, System.Int32 chunkByteSize, System.Int32 chunkNumber)
		ptr += 1
		ptr. = group

		if (group < 128)
		    group = ptr
		    ptr += 1
		    group. = group
		    group = ptr
		    ptr += 1
		    group = totalBits
		    group. = group

		    if (totalBits >= 128)
                goto INSN_1839888F0
            endif
		    group = ptr
		    ptr += 1
		    group. = totalBits
		    totalBits = ptr
		    ptr += 1
		    totalBits. = 0

		    if (constant7 >= 128)
                goto INSN_183988940
            endif
		    ptr += 1
		    ptr. = 0
		    totalBits = ptr
		    ptr += 1
		    totalBits. = 0

		    if (constant10 >= 128)
                goto INSN_183988990
            endif
		    ptr. = 0
		    System.Int32 local6 = ptr + 1
		    return local6
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetFragmentationHelper
	static System.Int32 ReadHeader(System.Byte[] buffer, System.Int32 ptr, System.Int32& group, System.Int32& totalBits, System.Int32& chunkByteSize, System.Int32& chunkNumber)
		ulong local6 = 0
		ptr += 1
		System.Byte local7 = buffer[ptr]
		local6 += 7
		group.m_value = local6
		System.Int32 length = buffer.Length
		ptr += 1
		System.Byte local9 = buffer[ptr]
		local7 = local9
		local6 += 7
		totalBits.m_value = local6
		System.Int32 length2 = buffer.Length
		ptr += 1
		System.Byte local11 = buffer[ptr]
		local7 = local11
		local6 += 7
		System.Int32 length3 = buffer.Length
		ptr += 1
		System.Byte local13 = buffer[ptr]
		local7 = local13
		local6 += 7
		return ptr
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetFragmentationHelper
	static System.Int32 GetFragmentationHeaderSize(System.Int32 groupId, System.Int32 totalBytes, System.Int32 chunkByteSize, System.Int32 numChunks)
		 += 1

		if (groupId < 128)
		     += 1

		    if (groupId >= 128)
                goto INSN_183988690
            endif
		     += 1

		    if (chunkByteSize >= 128)
                goto INSN_1839886B0
            endif
		     += 1

		    if (numChunks >= 128)
                goto INSN_1839886D0
            endif
		    return 4



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetFragmentationHelper
	static System.Int32 GetBestChunkSize(System.Int32 group, System.Int32 totalBytes, System.Int32 mtu)
		mtu += 18446744073709551607

		System.Int32 fragmentationHeaderSize = Lidgren.Network.NetFragmentationHelper.GetFragmentationHeaderSize(group, totalBytes, mtu, totalBytes) //(Int32 groupId, Int32 totalBytes, Int32 chunkByteSize, Int32 numChunks)
		mtu -= fragmentationHeaderSize
		fragmentationHeaderSize = totalBytes
		group = totalBytes
		group -= totalBytes
		System.Int32 local5 = fragmentationHeaderSize + 1
		System.Int64 local6 = 4
		if (group >= totalBytes) local5 = fragmentationHeaderSize
		fragmentationHeaderSize = group
		local6 += 1

		if (fragmentationHeaderSize < 128)
		    fragmentationHeaderSize = totalBytes
		    local6 += 1

		    if (fragmentationHeaderSize >= 128)
                goto INSN_1839885F0
            endif
		    fragmentationHeaderSize = mtu
		    local6 += 1

		    if (fragmentationHeaderSize >= 128)
                goto INSN_183988610
            endif
		    local6 += 1

		    if (local5 >= 128)
                goto INSN_183988630
            endif
		    local5 += local6

		    if (local5 < mtu)
		        fragmentationHeaderSize = mtu
		        return fragmentationHeaderSize


