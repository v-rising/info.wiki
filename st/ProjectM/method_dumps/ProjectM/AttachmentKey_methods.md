Type: AttachmentKey


	Generated Pseudocode:

	Declaring Type: ProjectM.AttachmentKey
	static ProjectM.AttachmentKey CreateEquipmentKey(ProjectM.PrefabGUID prefabGuid)
		ulong local1 = 0
		prefabGuid. = local1
		return prefabGuid



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachmentKey
	static ProjectM.AttachmentKey CreateCustomizationKey(ProjectM.CustomizationCategoryEnum categoryEnum, System.Int32 customizationIndex)
		ulong local2 = 0
		categoryEnum. = customizationIndex
		return categoryEnum



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachmentKey
	System.Boolean Equals(ProjectM.AttachmentKey other)
		ProjectM.CustomizationCategoryEnum customizationCategory = other.CustomizationCategory

		if (this.IsEquipment == customizationCategory)
		    ProjectM.CustomizationCategoryEnum customizationCategory2 = other.CustomizationCategory
		    ProjectM.PrefabGUID equipmentPrefabGUID = this.EquipmentPrefabGUID

		    [instruction error - managed method being called is null]

		    if (customizationCategory2 != constant2)
		        ProjectM.CustomizationCategoryEnum customizationCategory3 = other.CustomizationCategory

		        if (this.CustomizationCategory == customizationCategory3)
		            System.Boolean local7 = constant4 == constant3
		            return local7
		        endif
                
		        ulong local8 = 0
		        return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachmentKey
	System.Boolean Equals(System.Object obj)
		ProjectM.CustomizationCategoryEnum customizationCategory = this.CustomizationCategory

		System.Boolean boolean = customizationCategory.Equals(obj) //(Object obj)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachmentKey
	System.Int32 GetHashCode()
		ProjectM.CustomizationCategoryEnum customizationCategory = this.CustomizationCategory

		System.Int32 hashCode = customizationCategory.GetHashCode()
		return hashCode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachmentKey
	System.String ToString()
		ProjectM.CustomizationCategoryEnum customizationCategory = this.CustomizationCategory

		System.String string = customizationCategory.ToString()
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachmentKey
	static System.Boolean op_Inequality(ProjectM.AttachmentKey guid1, ProjectM.AttachmentKey guid2)
		ProjectM.CustomizationCategoryEnum customizationCategory = guid2.CustomizationCategory

		if (guid1.IsEquipment == customizationCategory)
		    ProjectM.CustomizationCategoryEnum customizationCategory2 = guid2.CustomizationCategory
		    ProjectM.PrefabGUID equipmentPrefabGUID = guid1.EquipmentPrefabGUID

		    [instruction error - managed method being called is null]

		    if (customizationCategory2 != constant2)
		        ProjectM.CustomizationCategoryEnum customizationCategory3 = guid2.CustomizationCategory

		        if (guid1.CustomizationCategory == customizationCategory3)
		            System.Boolean local7 = constant4 != constant3
		            return local7
		        endif
                
		        return True



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachmentKey
	static System.Boolean op_Equality(ProjectM.AttachmentKey guid1, ProjectM.AttachmentKey guid2)
		ProjectM.CustomizationCategoryEnum customizationCategory = guid2.CustomizationCategory

		if (guid1.IsEquipment == customizationCategory)
		    ProjectM.CustomizationCategoryEnum customizationCategory2 = guid2.CustomizationCategory
		    ProjectM.PrefabGUID equipmentPrefabGUID = guid1.EquipmentPrefabGUID

		    [instruction error - managed method being called is null]

		    if (customizationCategory2 != constant2)
		        ProjectM.CustomizationCategoryEnum customizationCategory3 = guid2.CustomizationCategory

		        if (guid1.CustomizationCategory == customizationCategory3)
		            System.Boolean local7 = constant4 == constant3
		            return local7
		        endif
                
		        ulong local8 = 0
		        return local8


