Type: MurMurHash3


	Generated Pseudocode:

	Declaring Type: StunShared.MurMurHash3
	static System.Int32 Hash(System.String text)
		ulong local2 = 0
		System.Text.UTF8Encoding uTF8Encoding = new System.Text.UTF8Encoding()

		uTF8Encoding..ctor()

		System.Byte[] bytes = uTF8Encoding.GetBytes(text) //(String s)
		System.IO.MemoryStream memoryStream = new System.IO.MemoryStream()

		memoryStream..ctor(bytes) //(Byte[] buffer)

		System.Int32 int32 = StunShared.MurMurHash3.Hash(memoryStream) //(Stream stream)

		if (memoryStream != 0)
		endif
        

		if (constant11 != 0)
            goto INSN_18259A6A8
        endif
		return int32
		throw new System.NullReferenceException()

		INSN_18259A6A8:



	Generated Pseudocode:

	Declaring Type: StunShared.MurMurHash3
	static System.Int32 Hash(System.IO.Stream stream)
		ulong local2 = 0
		System.Int64 local3 = 144
		System.IO.BinaryReader binaryReader = new System.IO.BinaryReader()

		binaryReader..ctor(stream) //(Stream input)
		System.Int32 4 = 4

		System.Byte[] byteArray = binaryReader.ReadBytes(4) //(Int32 count)
		System.Int32 length = byteArray.Length

		if (length != 0)
		    local2 += length
		    System.Int32 local8 = length - 1

		    if (local8 != 0)

		        if (local8 != 0)

		            if (local8 != 0)

		                if (local8 == 1)
		                    System.Byte local9 = byteArray[0]
		                    System.Byte local10 = byteArray[0]
		                    System.Byte local11 = byteArray[0]
		                    System.Byte local12 = byteArray[0]
		                    System.Int64 local13 = local9 * 0xCC9E2D51
		                    System.Int64 local14 = local13 * 0x1B873593
		                    local14 += 4208832276
		                else
		                    System.Byte local15 = byteArray[0]
		                    System.Byte local16 = byteArray[0]
		                    System.Byte local17 = byteArray[0]
		                    System.Int64 local18 = local15 * 0xCC9E2D51
		                    System.Int64 local19 = local18 * 0x1B873593
		                else
		                    System.Byte local20 = byteArray[0]
		                    System.Byte local21 = byteArray[0]
		                    System.Int64 local22 = local20 * 0xCC9E2D51
		                    System.Int64 local23 = local22 * 0x1B873593
		                else
		                    System.Byte local24 = byteArray[0]
		                    System.Int64 local25 = local24 * 0xCC9E2D51
		                    System.Int64 local26 = local25 * 0x1B873593
		                endif
                        
		            endif
                    
		        endif
                
		        System.Int64 local27 = 4

		        System.Byte[] byteArray2 = binaryReader.ReadBytes(local27) //(Int32 count)
		    endwhile
            
		    goto INSN_18259A9E8
            

		    if (binaryReader == 0)
                goto INSN_18259A919
            endif

		    INSN_18259A919:

		    if (local29 != 0)
                goto INSN_18259A9F3
            endif
		    System.Int64 local31 = local2 * 0x85EBCA6B
		    System.Int64 local32 = local31 * 0xC2B2AE35
		    local31 = local32
		    return local31
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()

		    INSN_18259A9E8:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18259A9F3:



	Generated Pseudocode:

	Declaring Type: StunShared.MurMurHash3
	static System.UInt32 rotl32(System.UInt32 x, System.Byte r)
		return x



	Generated Pseudocode:

	Declaring Type: StunShared.MurMurHash3
	static System.UInt32 fmix(System.UInt32 h)
		System.Int64 local1 = h * 0x85EBCA6B
		System.Int64 local2 = local1 * 0xC2B2AE35
		local1 = local2
		return local1


