Type: NetBitWriter


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitWriter
	static System.Byte ReadByte(System.Byte[] fromBuffer, System.Int32 numberOfBits, System.Int32 readBitOffset)
		readBitOffset -= 

		if (numberOfBits == 8)
		    System.Byte local3 = fromBuffer[readBitOffset]
		    return local3
		endif
        
		System.Int32 length = fromBuffer.Length
		 += readBitOffset
		System.Byte local5 = fromBuffer[readBitOffset]
		System.Int32 local6 = readBitOffset + 1
		numberOfBits -= 
		System.Int64 local7 = 8
		local7 -= 
		System.Int64 local8 = 255
		return local8
		System.Int64 local9 = 8
		local9 -= numberOfBits
		System.Int64 local10 = 255
		return local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitWriter
	static System.Void ReadBytes(System.Byte[] fromBuffer, System.Int32 numberOfBytes, System.Int32 readBitOffset, System.Byte[] destination, System.Int32 destinationByteOffset)
		numberOfBytes = readBitOffset
		readBitOffset -= 
		 -= readBitOffset
		 += 8
		ulong local6 = 0

		if (numberOfBytes > 0)
		    System.Int32 length = fromBuffer.Length
		    readBitOffset = numberOfBytes
		    numberOfBytes += 1
		     += 1
		    System.Byte local8 = fromBuffer[readBitOffset]
		    length = numberOfBytes
		    local6 += 1
		    System.Byte local9 = fromBuffer[length]
		endif
        
		return
		ulong local10 = 0

		System.Buffer.BlockCopy()
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitWriter
	static System.Void WriteByte(System.Byte source, System.Int32 numberOfBits, System.Byte[] destination, System.Int32 destBitOffset)

		if (numberOfBits != 0)
		    System.Int64 local4 = 8
		    System.Int64 local5 = 255
		    local4 -= numberOfBits
		    local4 -= destBitOffset
		    local4 -= numberOfBits
		    destBitOffset. = local5
		    destBitOffset += 1
		    numberOfBits -= local4
		    destBitOffset = numberOfBits
		    destBitOffset. = local5
		endif
        
		return
		numberOfBits -= source
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitWriter
	static System.Void WriteBytes(System.Byte[] source, System.Int32 sourceByteOffset, System.Int32 numberOfBytes, System.Byte[] destination, System.Int32 destBitOffset)
		 += 1

		if (constant1 != 0)
		    System.Int64 local5 = 8
		    local5 -= constant1

		    if (numberOfBytes > 0)
		        numberOfBytes = sourceByteOffset
		        System.Byte local6 = source[numberOfBytes]
		         += 1
		        System.Int64 local8 = 0xFFFFFFFF
		        destination[0] = local8
		        numberOfBytes += 1
		        numberOfBytes -= sourceByteOffset
		        destination[0] = local6
		    endwhile
            
		    goto INSN_18397E427
            
		endif
        
		return
		endif
    

		System.Buffer.BlockCopy()
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitWriter
	static System.UInt16 ReadUInt16(System.Byte[] fromBuffer, System.Int32 numberOfBits, System.Int32 readBitOffset)

		if (numberOfBits > 8)
		    System.Int32 8 = 8

		    System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(fromBuffer, 8, readBitOffset) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		    System.Byte byte2 = Lidgren.Network.NetBitWriter.ReadByte(fromBuffer, numberOfBits, readBitOffset) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		    byte2 = byte
		    return byte2
		endif
        

		System.Byte byte3 = Lidgren.Network.NetBitWriter.ReadByte(fromBuffer, numberOfBits, readBitOffset) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return byte3



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitWriter
	static System.UInt32 ReadUInt32(System.Byte[] fromBuffer, System.Int32 numberOfBits, System.Int32 readBitOffset)

		if (numberOfBits > 8)
		    System.Int32 8 = 8

		    System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(fromBuffer, 8, readBitOffset) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		    readBitOffset += 8

		    if (numberOfBits > 8)
		        System.Int32 8 = 8

		        System.Byte byte2 = Lidgren.Network.NetBitWriter.ReadByte(fromBuffer, 8, readBitOffset) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		        if (numberOfBits > 8)
		            System.Int32 8 = 8

		            System.Byte byte3 = Lidgren.Network.NetBitWriter.ReadByte(fromBuffer, 8, readBitOffset) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		            System.Byte byte4 = Lidgren.Network.NetBitWriter.ReadByte(fromBuffer, 8, readBitOffset) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		        else

		            System.Byte byte5 = Lidgren.Network.NetBitWriter.ReadByte(fromBuffer, numberOfBits, readBitOffset) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		        endif
                
		        return byte5
		    endif
            

		    System.Byte byte6 = Lidgren.Network.NetBitWriter.ReadByte(fromBuffer, numberOfBits, readBitOffset) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		endif
        

		System.Byte byte7 = Lidgren.Network.NetBitWriter.ReadByte(fromBuffer, numberOfBits, readBitOffset) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)
		return byte7



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitWriter
	static System.Void WriteUInt16(System.UInt16 source, System.Int32 numberOfBits, System.Byte[] destination, System.Int32 destinationBitOffset)

		if (numberOfBits != 0)

		    if (numberOfBits > 8)
		        System.Int64 local5 = 8

		        Lidgren.Network.NetBitWriter.WriteByte(source, local5, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)

		        if (numberOfBits <= 0)
                    goto INSN_18397E496
                endif
		    endif
            

		    Lidgren.Network.NetBitWriter.WriteByte(source, numberOfBits, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)

		    INSN_18397E496:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitWriter
	static System.Int32 WriteUInt32(System.UInt32 source, System.Int32 numberOfBits, System.Byte[] destination, System.Int32 destinationBitOffset)
		ulong local4 = 0

		if (numberOfBits > 8)
		    System.Int32 8 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(source, 8, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		    destinationBitOffset += 8

		    if (numberOfBits > 8)
		        System.Int32 8 = 8

		        Lidgren.Network.NetBitWriter.WriteByte(source, 8, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)

		        if (numberOfBits > 8)
		            System.Int32 8 = 8

		            Lidgren.Network.NetBitWriter.WriteByte(source, 8, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		        else
		        endif
                

		        Lidgren.Network.NetBitWriter.WriteByte(source, numberOfBits, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		        return source



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetBitWriter
	static System.Int32 WriteUInt64(System.UInt64 source, System.Int32 numberOfBits, System.Byte[] destination, System.Int32 destinationBitOffset)
		ulong local4 = 0

		if (numberOfBits > 8)
		    System.Int32 8 = 8

		    Lidgren.Network.NetBitWriter.WriteByte(source, 8, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)

		    if (numberOfBits > 8)
		        System.Int32 8 = 8

		        Lidgren.Network.NetBitWriter.WriteByte(source, 8, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		        destinationBitOffset += 16

		        if (numberOfBits > 8)
		            System.Int32 8 = 8

		            Lidgren.Network.NetBitWriter.WriteByte(source, 8, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)

		            if (numberOfBits > 8)
		                System.Int32 8 = 8

		                Lidgren.Network.NetBitWriter.WriteByte(source, 8, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		                destinationBitOffset += 16

		                if (numberOfBits > 8)
		                    System.Int32 8 = 8

		                    Lidgren.Network.NetBitWriter.WriteByte(source, 8, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)

		                    if (numberOfBits > 8)
		                        System.Int32 8 = 8

		                        Lidgren.Network.NetBitWriter.WriteByte(source, 8, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		                        destinationBitOffset += 16

		                        if (numberOfBits > 8)
		                            System.Int32 8 = 8

		                            Lidgren.Network.NetBitWriter.WriteByte(source, 8, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		                            System.Int32 8 = 8
		                        endif
                                
		                    endif
                            

		                    Lidgren.Network.NetBitWriter.WriteByte(source, numberOfBits, destination, destinationBitOffset) //(Byte source, Int32 numberOfBits, Byte[] destination, Int32 destBitOffset)
		                    return 


