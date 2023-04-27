Wipe tower depends on the ordering of extruders, which in turn depends on everything. It also decides what the wipe_into_infill wipe_into_object features will do, and that too depends on many of the settings.

![image](https://user-images.githubusercontent.com/35607411/234876745-9d86a093-7b3c-4662-9593-0f4608d5e618.png)



- **Wipe into this object's infill** `[this->add("wipe_into_infill", coBool)]` -- Purging after toolchange will be done inside this object's infills. This lowers the amount of waste but may result in longer print time due to additional travel moves.
- **Wipe into this object** `[this->add("wipe_into_objects", coBool)]` -- Object will be used to purge the nozzle after a toolchange to save material that would otherwise end up in the wipe tower and decrease print time. The colors of the objects will be mixed as a result.

