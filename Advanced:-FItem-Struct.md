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

Make sure to use the correct property specifiers or it will not compile.

After doing this, simply rebuild from source and you will now see the changes in editor.