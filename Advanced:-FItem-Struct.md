This page is about how you can add data to items.

It is very simple, however you will have to rebuild the plugin from source.

The plugin's source folder contains files called "ConveyorSystem.h" and "ConveyorSystem.cpp".

Inside "ConveyorSystem.h" you will find this USTRUCT:

```cpp
USTRUCT(BlueprintType)
struct FItem {
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere, BlueprintReadWrite, SaveGame, Category = "Conveyor")
		FName Name;
	UPROPERTY(SaveGame)
		double Progress;
	
	Connection* currentConnection;

	inline bool operator==(FItem other) const;
	FVector getWorldLocation();
};
```

To add extra properties, simply add them here, for example, below I added a "Durability" property:

```cpp
USTRUCT(BlueprintType)
struct FItem {
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere, BlueprintReadWrite, SaveGame, Category = "Conveyor")
		FName Name;
	UPROPERTY(SaveGame)
		double Progress;
	UPROPERTY(EditAnywhere, BlueprintReadWrite, SaveGame, Category = "Conveyor")
		double Durability;
	
	Connection* currentConnection;

	inline bool operator==(FItem other) const;
	FVector getWorldLocation();
};
```

In addition, if you wish to use the new property in the saved data, you will need to work a little further. Below the FItem struct in the ConveyorSystem.h file is the FItemSaveData struct, which looks as such:

```cpp
USTRUCT(BlueprintType)
struct FItemSaveData {
	GENERATED_BODY()
public:
	UPROPERTY(SaveGame)
		FItem Item;
	UPROPERTY(SaveGame)
		FVector FromConnectionLoc;
	UPROPERTY(SaveGame)
		FVector ToConnectionLoc;
	
	static FItemSaveData getItemSaveData(FItem* Item);
};
```

Simply add the desired property with ONLY the SaveGame property specifier. For durability it will look as such:

```cpp
USTRUCT(BlueprintType)
struct FItemSaveData {
	GENERATED_BODY()
public:
	UPROPERTY(SaveGame)
		FItem Item;
	UPROPERTY(SaveGame)
		FVector FromConnectionLoc;
	UPROPERTY(SaveGame)
		FVector ToConnectionLoc;
	UPROPERTY(SaveGame)
		double Durability;

	
	static FItemSaveData getItemSaveData(FItem* Item);
};
```

Make sure to use the correct property specifiers or it will not compile.

In addition to this, you will also need to modify the FItemSaveData::getItemSaveData function in order to correctly get the save data from an item. To do this, scroll at the end of the ConveyorSystem.cpp file, where you will find this:
```cpp
FItemSaveData FItemSaveData::getItemSaveData(FItem* Item)
{
	FItemSaveData out;
	out.Item = *Item;
	out.FromConnectionLoc = Item->currentConnection->From->Location;
	out.ToConnectionLoc = Item->currentConnection->To->Location;
	return out;
}
```

Simply add a line before the return value to include the new property, as such:
```cpp
FItemSaveData FItemSaveData::getItemSaveData(FItem* Item)
{
	FItemSaveData out;
	out.Item = *Item;
	out.FromConnectionLoc = Item->currentConnection->From->Location;
	out.ToConnectionLoc = Item->currentConnection->To->Location;
	out.Durability = Item->Durabiility;
	return out;
}
```

After doing this, simply rebuild from source and you will now see the changes in editor.