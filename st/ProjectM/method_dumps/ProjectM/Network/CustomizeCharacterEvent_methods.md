Type: CustomizeCharacterEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CustomizeCharacterEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Byte skintoneIndex = this.SkintoneIndex

		netBuffer.Write(skintoneIndex) //(Byte source)
		System.Byte faceIndex = this.FaceIndex

		netBuffer.Write(faceIndex) //(Byte source)
		System.Byte eyeColorIndex = this.EyeColorIndex

		netBuffer.Write(eyeColorIndex) //(Byte source)
		System.Byte hairStyleIndex = this.HairStyleIndex

		netBuffer.Write(hairStyleIndex) //(Byte source)
		System.Byte hairColorIndex = this.HairColorIndex

		netBuffer.Write(hairColorIndex) //(Byte source)
		System.Byte featuresIndex = this.FeaturesIndex

		netBuffer.Write(featuresIndex) //(Byte source)
		System.Byte accessoriesIndex = this.AccessoriesIndex

		netBuffer.Write(accessoriesIndex) //(Byte source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CustomizeCharacterEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()
		this.BodyTypeIndex = byte

		System.Byte byte2 = netBuffer.ReadByte()
		this.SkintoneIndex = byte2

		System.Byte byte3 = netBuffer.ReadByte()
		this.FaceIndex = byte3

		System.Byte byte4 = netBuffer.ReadByte()
		this.EyeColorIndex = byte4

		System.Byte byte5 = netBuffer.ReadByte()
		this.HairStyleIndex = byte5

		System.Byte byte6 = netBuffer.ReadByte()
		this.HairColorIndex = byte6

		System.Byte byte7 = netBuffer.ReadByte()
		this.FeaturesIndex = byte7

		System.Byte byte8 = netBuffer.ReadByte()
		this.AccessoriesIndex = byte8
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CustomizeCharacterEvent
	System.Boolean ContainsValidData(Unity.Entities.Entity customizationSettingsEntity, ProjectM.Shared.UserContentFlags userContent, Unity.Entities.EntityManager entityManager)
		System.Int32 local4 = userContent.value__

		ProjectM.CharacterCustomizationSettingsComponent componentData = .GetComponentData<ProjectM.CharacterCustomizationSettingsComponent>(customizationSettingsEntity) //(Entity entity)

		if (constant22 < 2)

		    if (this.SkintoneIndex < GetComponentData)

		        if (this.EyeColorIndex < componentData)

		            if (this.HairColorIndex < componentData)

		                if (constant22 == 0)

		                    Unity.Entities.DynamicBuffer`1<ProjectM.MaleFacesEntry> buffer = .GetBuffer<ProjectM.MaleFacesEntry>(customizationSettingsEntity) //(Entity entity)

		                    Unity.Entities.DynamicBuffer`1<ProjectM.MaleHairsEntry> buffer2 = .GetBuffer<ProjectM.MaleHairsEntry>(customizationSettingsEntity) //(Entity entity)

		                    Unity.Entities.DynamicBuffer`1<ProjectM.MaleFeaturesEntry> buffer3 = .GetBuffer<ProjectM.MaleFeaturesEntry>(customizationSettingsEntity) //(Entity entity)

		                    Unity.Entities.DynamicBuffer`1<ProjectM.MaleAccessoriesEntry> buffer4 = .GetBuffer<ProjectM.MaleAccessoriesEntry>(customizationSettingsEntity) //(Entity entity)
		                    throw new System.NullReferenceException()

		                    if (local12 != 0)
		                        throw new System.NullReferenceException()

		                        if (local15 != 0)
		                            throw new System.NullReferenceException()

		                            if (local18 != 0)
		                                throw new System.NullReferenceException()

		                                if (local21 != 0)
                                            goto INSN_184B8483D
                                        endif
		                            endif
                                    
		                            ulong local22 = 0
		                            return local22
		                        endif
                                

		                        if (constant22 != 1)
                                    goto INSN_184B84844
                                endif

		                        Unity.Entities.DynamicBuffer`1<ProjectM.FemaleFacesEntry> buffer5 = .GetBuffer<ProjectM.FemaleFacesEntry>(customizationSettingsEntity) //(Entity entity)

		                        Unity.Entities.DynamicBuffer`1<ProjectM.FemaleHairsEntry> buffer6 = .GetBuffer<ProjectM.FemaleHairsEntry>(customizationSettingsEntity) //(Entity entity)

		                        Unity.Entities.DynamicBuffer`1<ProjectM.FemaleFeaturesEntry> buffer7 = .GetBuffer<ProjectM.FemaleFeaturesEntry>(customizationSettingsEntity) //(Entity entity)

		                        Unity.Entities.DynamicBuffer`1<ProjectM.FemaleAccessoriesEntry> buffer8 = .GetBuffer<ProjectM.FemaleAccessoriesEntry>(customizationSettingsEntity) //(Entity entity)
		                        throw new System.NullReferenceException()

		                        if (local29 != 0)
		                            throw new System.NullReferenceException()

		                            if (local32 != 0)
		                                throw new System.NullReferenceException()

		                                if (local35 != 0)

		                                    System.Boolean boolean = this.CheckFeaturesRequirements<ProjectM.FemaleAccessoriesEntry>()

		                                    if (boolean != False)

		                                        INSN_184B8483D:

		                                        INSN_184B84844:
		                                        System.NotImplementedException notImplementedException = new System.NotImplementedException()

		                                        notImplementedException..ctor("Unless we added a third gender, this won't happen due to clamping above") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CustomizeCharacterEvent
	System.Boolean CheckFeaturesRequirements(System.Byte index, ProjectM.Shared.UserContentFlags userContent, Unity.Entities.DynamicBuffer`1<T> features)
		System.Int32 local4 = userContent.value__

		System.Int32 length = features.Length

		if (index < length)
		      = length.

		    [instruction error - managed method being called is null]
		    System.Boolean local6 = length == length
		else
		    ulong local7 = 0
		endif
        
		return local7


