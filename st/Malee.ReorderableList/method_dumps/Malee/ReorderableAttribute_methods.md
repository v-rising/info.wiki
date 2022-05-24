Type: ReorderableAttribute


	Generated Pseudocode:

	Declaring Type: Malee.ReorderableAttribute
	System.Void .ctor()

		base..ctor()
		this.add = True
		this.draggable = True
		this.sortable = True
		return



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableAttribute
	System.Void .ctor(System.String elementNameProperty)

		base..ctor()
		this.elementNameProperty = elementNameProperty
		this.add = True
		this.draggable = True
		ulong local3 = 0
		this.elementNameOverride = local3
		this.elementIconPath = local3
		this.sortable = True
		return



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableAttribute
	System.Void .ctor(System.String elementNameProperty, System.String elementIconPath)

		base..ctor()
		this.elementNameProperty = elementNameProperty
		this.add = True
		this.draggable = True
		this.elementIconPath = elementIconPath
		this.sortable = True
		return



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableAttribute
	System.Void .ctor(System.String elementNameProperty, System.String elementNameOverride, System.String elementIconPath)

		base..ctor()
		this.elementNameProperty = elementNameProperty
		this.elementNameOverride = elementNameOverride
		this.elementIconPath = elementIconPath
		return



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableAttribute
	System.Void .ctor(System.Boolean add, System.Boolean remove, System.Boolean draggable, System.String elementNameProperty, System.String elementIconPath)

		base..ctor()
		this.elementNameProperty = 0
		this.add = add
		this.remove = remove
		this.draggable = draggable
		this.elementIconPath = 0
		return



	Generated Pseudocode:

	Declaring Type: Malee.ReorderableAttribute
	System.Void .ctor(System.Boolean add, System.Boolean remove, System.Boolean draggable, System.String elementNameProperty, System.String elementNameOverride, System.String elementIconPath)

		base..ctor()
		this.elementNameProperty = 0
		this.add = add
		this.remove = remove
		this.draggable = draggable
		this.elementNameOverride = 0
		this.elementIconPath = 0
		return


