Type: NetBitWriter


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBitWriter
	static System.Byte ReadByte(Unity.Collections.NativeArray`1<System.Byte> fromBuffer, System.Int32 numberOfBits, System.Int32 readBitOffset)
		readBitOffset -= 

		if (numberOfBits == 8)
		    return constant2
		endif
        
		fromBuffer += readBitOffset
		System.Int64 local3 = 8
		System.Int64 local4 = 255
		local3 -= fromBuffer
		numberOfBits -= fromBuffer
		return local4
		numberOfBits -= numberOfBits
		return local4



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBitWriter
	static System.Void ReadBytes(Unity.Collections.NativeArray`1<System.Byte> fromBuffer, System.Int32 numberOfBytes, System.Int32 readBitOffset, Unity.Collections.NativeArray`1<System.Byte> destination, System.Int32 destinationByteOffset)
		numberOfBytes = readBitOffset
		readBitOffset -= 
		 -= readBitOffset
		 += 8

		if (numberOfBytes > 0)
		    readBitOffset = numberOfBytes
		    System.Int32 local6 = numberOfBytes + 1
		     += 1

		    if (numberOfBytes == 0)
		    endif
            
		    return

		    Unity.Collections.NativeArray`1.Copy()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBitWriter
	static System.Void ReadBytes(Unity.Collections.NativeArray`1<System.Byte> fromBuffer, System.Int32 numberOfBytes, System.Int32 readBitOffset, System.Byte[] destination, System.Int32 destinationByteOffset)
		numberOfBytes = readBitOffset
		readBitOffset -= 
		 -= readBitOffset
		 += 8
		ulong local6 = 0

		if (numberOfBytes > 0)
		    readBitOffset = numberOfBytes
		    System.Int32 local7 = readBitOffset + 1
		     += 1
		    local6 += 1
		endif
        
		return

		Unity.Collections.NativeArray`1.Copy()
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBitWriter
	static System.Void WriteByte(System.Byte source, System.Int32 numberOfBits, Unity.Collections.NativeArray`1<System.Byte> destination, System.Int32 destBitOffset)

		if (numberOfBits != 0)
		    System.Int64 local4 = 8
		    System.Int64 local5 = 255
		    local4 -= numberOfBits
		    local4 -= destBitOffset
		    local4 -= numberOfBits
		    numberOfBits -= local4
		    destBitOffset.m_value = local4
		    destBitOffset. = local5
		    local4 -= local4
		    destBitOffset.m_value = local5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBitWriter
	static System.Void WriteBytes(Unity.Collections.NativeArray`1<System.Byte> source, System.Int32 sourceByteOffset, System.Int32 numberOfBytes, Unity.Collections.NativeArray`1<System.Byte> destination, System.Int32 destBitOffset)
		 += 1

		if (constant4 != 0)
		    System.Int64 local5 = 8
		    local5 -= constant4

		    if (numberOfBytes <= 0)
                goto INSN_18450E20F
            endif
		    numberOfBytes = sourceByteOffset
		     -= constant4
		     -= constant7
		     += numberOfBytes
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (numberOfBytes == 0)
		    else

		        Unity.Collections.NativeArray`1.Copy()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBitWriter
	static System.UInt16 ReadUInt16(Unity.Collections.NativeArray`1<System.Byte> fromBuffer, System.Int32 numberOfBits, System.Int32 readBitOffset)

		if (numberOfBits > 8)
		    System.Int64 local5 = 8
		    readBitOffset -= 

		    if (numberOfBits != 8)
		        local5 -= readBitOffset
		    else
		    endif
            
		    numberOfBits -= local5
		    readBitOffset += local5
		    readBitOffset -= local3

		    if (numberOfBits != local5)
                goto INSN_18450DAF7
            endif

		    if (numberOfBits != local5)
                goto INSN_18450DAF7
            endif
		    return local3

		    INSN_18450DAF7:
		    readBitOffset += 18446744073709551608
		    readBitOffset += numberOfBits
		    local5 -= readBitOffset
		    numberOfBits -= readBitOffset
		    return local3
		    local5 -= numberOfBits
		    return local3
		endif
        
		readBitOffset -= 

		if (readBitOffset != 1)
            goto INSN_18450DBAE
        endif

		if (numberOfBits != 8)
            goto INSN_18450DBAE
        endif
		return numberOfBits

		INSN_18450DBAE:
		readBitOffset += readBitOffset
		System.Int64 local7 = 8
		System.Int64 local8 = 255
		local7 -= readBitOffset
		numberOfBits -= readBitOffset
		return local8
		numberOfBits -= numberOfBits
		return local8



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBitWriter
	static System.UInt32 ReadUInt32(Unity.Collections.NativeArray`1<System.Byte> fromBuffer, System.Int32 numberOfBits, System.Int32 readBitOffset)

		if (numberOfBits > 8)
		    System.Int64 local4 = 255
		    System.Int64 local5 = 8
		    readBitOffset -= 

		    if (numberOfBits != 8)
		        local5 -= readBitOffset
		    else
		    endif
            
		    readBitOffset += local5
		    numberOfBits -= local5

		    if (numberOfBits <= local5)
                goto INSN_18450DEFB
            endif
		    readBitOffset -= local3

		    if (numberOfBits == local5)
                goto INSN_18450DD36
            endif
		    local5 -= readBitOffset

		    INSN_18450DD36:
		    numberOfBits -= local5

		    if (numberOfBits <= local5)
                goto INSN_18450DE69
            endif
		    readBitOffset -= readBitOffset

		    if (numberOfBits == local5)
                goto INSN_18450DDB1
            endif
		    local5 -= readBitOffset
		    readBitOffset = numberOfBits

		    INSN_18450DDB1:
		    readBitOffset += local5
		    numberOfBits += 18446744073709551608
		    readBitOffset -= local7

		    if (readBitOffset != 1)
                goto INSN_18450DE00
            endif

		    if (numberOfBits != local5)
                goto INSN_18450DE00
            endif

		    INSN_18450DE00:
		    readBitOffset += 18446744073709551608
		    readBitOffset += numberOfBits
		    local5 -= readBitOffset
		    numberOfBits -= readBitOffset
		    local5 -= numberOfBits

		    INSN_18450DE69:
		    readBitOffset -= local4

		    if (readBitOffset != 1)
                goto INSN_18450DE80
            endif

		    if (local8 != 24)
                goto INSN_18450DE80
            endif

		    INSN_18450DE80:
		    local8 += readBitOffset
		    local5 -= local8
		    numberOfBits -= local8
		    System.Int64 local9 = 0xFFFFFFF8
		    local9 -= local8
		    return local4

		    INSN_18450DEFB:
		    readBitOffset -= local4

		    if (local8 != 1)
                goto INSN_18450DF18
            endif

		    if (local8 != 16)
                goto INSN_18450DF18
            endif

		    INSN_18450DF18:
		    local4 += readBitOffset
		    local5 -= local4
		    numberOfBits -= local4
		    System.Int64 local10 = 0xFFFFFFF0
		    local10 -= local8
		endif
        
		readBitOffset -= 

		if (local4 != 1)
            goto INSN_18450DFA1
        endif

		if (numberOfBits != 8)
            goto INSN_18450DFA1
        endif
		return numberOfBits

		INSN_18450DFA1:
		readBitOffset += readBitOffset
		System.Int64 local11 = 8
		System.Int64 local12 = 255
		local11 -= readBitOffset
		numberOfBits -= readBitOffset
		return local12
		numberOfBits -= numberOfBits
		return local12



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBitWriter
	static System.Void WriteUInt16(System.UInt16 source, System.Int32 numberOfBits, Unity.Collections.NativeArray`1<System.Byte> destination, System.Int32 destinationBitOffset)

		if (numberOfBits != 0)

		    if (numberOfBits > 8)
		        System.Int64 local4 = 8
		        local4 -= destinationBitOffset
		        System.Int64 local5 = 255
		        destinationBitOffset.m_value = local5
		        local4. = source
		        local4 -= 
		        destinationBitOffset.m_value = local5

		        if (numberOfBits <= 0)
                    goto INSN_18450E347
                endif
		        destinationBitOffset += 8
		    endif
            

		    Stunlock.Network.NetBitWriter.WriteByte()

		    INSN_18450E347:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBitWriter
	static System.Int32 WriteUInt32(System.UInt32 source, System.Int32 numberOfBits, Unity.Collections.NativeArray`1<System.Byte> destination, System.Int32 destinationBitOffset)

		if (numberOfBits > 8)
		    System.Int64 local5 = 8
		    local5 -= destinationBitOffset
		    System.Int64 local6 = 255
		    numberOfBits = destinationBitOffset
		    numberOfBits.m_value = local6
		    destination. = source
		    local4 += source
		    local5 -= destinationBitOffset
		    local4. = local6
		    destinationBitOffset += local5
		    numberOfBits -= local5

		    if (numberOfBits > local5)
		        local5 -= destinationBitOffset
		        destinationBitOffset.m_value = local5
		        destinationBitOffset. = source
		        local5 -= destinationBitOffset
		        local7. = local6
		        destinationBitOffset += local5
		        numberOfBits -= local5

		        if (numberOfBits > local5)
		            local5 -= destinationBitOffset
		            destinationBitOffset.m_value = local5
		            destinationBitOffset. = source
		            local5 -= destinationBitOffset
		            destinationBitOffset.m_value = local6

		            Stunlock.Network.NetBitWriter.WriteByte()
		        else

		            Stunlock.Network.NetBitWriter.WriteByte()
		        else

		            if (numberOfBits != 0)
		                local5 -= numberOfBits
		            else

		                if (numberOfBits != 0)
		                    System.Int64 local12 = 8
		                    System.Int64 local13 = 255
		                    local12 -= numberOfBits
		                endif
                        
		                local12 -= destinationBitOffset
		                local12 -= numberOfBits
		                numberOfBits -= local12
		                destinationBitOffset.m_value = local13
		                destinationBitOffset. = local13
		                local12 -= local12
		                destinationBitOffset.m_value = local13
		            endif
                    
		            return local4



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetBitWriter
	static System.Int32 WriteUInt64(System.UInt64 source, System.Int32 numberOfBits, Unity.Collections.NativeArray`1<System.Byte> destination, System.Int32 destinationBitOffset)

		if (numberOfBits > 8)
		    System.Int64 local4 = 8
		    local4 -= destinationBitOffset
		    System.Int64 local5 = 255
		    numberOfBits = destinationBitOffset
		    numberOfBits.m_value = local5
		    source. = source
		    source += source
		    local4 -= destinationBitOffset
		    source.m_value = local5
		    destinationBitOffset += local4
		    numberOfBits -= local4

		    if (numberOfBits > local4)
		        local4 -= destinationBitOffset
		        destinationBitOffset.m_value = source
		        destinationBitOffset. = source
		        local4 -= destinationBitOffset
		        source.m_value = local5
		        destinationBitOffset += local4
		        numberOfBits -= local4

		        if (numberOfBits > local4)
		            local4 -= destinationBitOffset
		            destinationBitOffset.m_value = source
		            destinationBitOffset. = source
		            local4 -= destinationBitOffset
		            local4.m_value = local5
		            destinationBitOffset += local4
		            numberOfBits -= local4

		            if (numberOfBits > local4)
		                local4 -= destinationBitOffset
		                destinationBitOffset.m_value = source
		                destinationBitOffset. = source
		                local4 -= destinationBitOffset
		                local4.m_value = local5
		                destinationBitOffset += local4
		                numberOfBits -= local4

		                if (numberOfBits > local4)
		                    local4 -= destinationBitOffset
		                    destinationBitOffset.m_value = source
		                    destinationBitOffset. = source
		                    local4 -= destinationBitOffset
		                    local4.m_value = local5
		                    destinationBitOffset += local4
		                    numberOfBits -= local4

		                    if (numberOfBits > local4)
		                        local4 -= destinationBitOffset
		                        destinationBitOffset.m_value = source
		                        destinationBitOffset. = source
		                        local4 -= destinationBitOffset
		                        local4.m_value = local5
		                        destinationBitOffset += local4
		                        numberOfBits -= local4

		                        if (numberOfBits > local4)
		                            local4 -= destinationBitOffset
		                            destinationBitOffset.m_value = source
		                            destinationBitOffset. = source
		                            local4 -= destinationBitOffset
		                            local4.m_value = local5
		                            destinationBitOffset += local4
		                            numberOfBits -= local4

		                            if (numberOfBits > local4)
		                                numberOfBits = destinationBitOffset
		                                local4 -= destinationBitOffset
		                                numberOfBits.m_value = local4
		                                numberOfBits. = source
		                                local4 -= local5
		                                numberOfBits.m_value = local5
		                            else

		                                Stunlock.Network.NetBitWriter.WriteByte()
		                            else

		                                Stunlock.Network.NetBitWriter.WriteByte()
		                            else

		                                if (numberOfBits != 0)
		                                    local4 -= numberOfBits
		                                else

		                                    if (numberOfBits != 0)
		                                        System.Int64 local8 = 8
		                                        System.Int64 local9 = 255
		                                        local8 -= numberOfBits
		                                    endif
                                            
		                                    local8 -= destinationBitOffset
		                                    local8 -= numberOfBits
		                                    numberOfBits -= local8
		                                    destinationBitOffset.m_value = 
		                                    destinationBitOffset. = local9
		                                    local8 -= local8
		                                    destinationBitOffset.m_value = local9
		                                endif
                                        
		                                return 


