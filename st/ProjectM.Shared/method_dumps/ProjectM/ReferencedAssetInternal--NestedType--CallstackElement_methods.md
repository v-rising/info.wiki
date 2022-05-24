Type: CallstackElement


	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/CallstackElement
	static ProjectM.ReferencedAssetInternal/CallstackElement Field(ProjectM.ReferencedAssetAssemblyDataCache/IReferencedAssetData reference)
		reference. = 0
		reference. = il2cppMethodInfo
		reference. = 0
		reference. = 0
		return reference



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/CallstackElement
	static ProjectM.ReferencedAssetInternal/CallstackElement CollectionElement(ProjectM.ReferencedAssetAssemblyDataCache/IReferencedAssetData reference, System.Int32 collectionIndex)
		reference. = 0
		reference. = collectionIndex
		reference. = 1
		reference. = il2cppMethodInfo
		return reference



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/CallstackElement
	System.Void .ctor(ProjectM.ReferencedAssetAssemblyDataCache/IReferencedAssetData reference, System.Boolean isCollection, System.Int32 collectionIndex)
		this.Reference = reference
		this.CollectionIndex = collectionIndex
		this.IsCollectionElement = isCollection
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/CallstackElement
	System.String ToString()

		if (this.IsCollectionElement == False)

		    [instruction error - managed method being called is null]
		    return "{0}[{1}]"
		endif
        

		[instruction error - managed method being called is null]
		System.Int32 collectionIndex = this.CollectionIndex

		System.String string = System.String.Format("{0}[{1}]", "{0}[{1}]", "{0}[{1}]") //(String format, Object arg0, Object arg1)
		return string
		throw new System.NullReferenceException()


