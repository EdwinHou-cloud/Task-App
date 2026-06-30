# TaskApp - Gestión de Tareas

Aplicación Android desarrollada con Jetpack Compose y Room Database para registrar, visualizar, actualizar y eliminar tareas.

## Funcionalidades

- Agregar nuevas tareas (título y descripción)
- Listar todas las tareas guardadas
- Editar una tarea existente
- Eliminar tareas con confirmación
- Marcar tareas como completadas

## Tecnologías

- Kotlin
- Jetpack Compose
- Room Database
- ViewModel
- StateFlow
- Coroutines

## Cómo ejecutar

1. Clonar el repositorio
2. Abrir en IntelliJ IDEA o Android Studio
3. Configurar Gradle JVM con un JDK 17 o 21 completo
4. Ejecutar en emulador o dispositivo con Android 7.0+ (API 24+)

## Dependencias (app/build.gradle.kts)

```kotlin
implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.7")
implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.8.7")
implementation(platform("androidx.compose:compose-bom:2024.11.00"))
implementation("androidx.compose.ui:ui")
implementation("androidx.compose.material3:material3")
implementation("androidx.compose.material:material-icons-extended")
implementation("androidx.room:room-runtime:2.6.1")
implementation("androidx.room:room-ktx:2.6.1")
ksp("androidx.room:room-compiler:2.6.1")
```

---

## Arquitectura utilizada

La aplicación implementa el patrón MVVM (Model - View - ViewModel), separando la interfaz, la lógica de negocio y el acceso a datos.

```
UI (Compose)
    |
TaskViewModel  ->  StateFlow<List<Task>>
    |
TaskRepository
    |
Room Database (TaskDao + TaskDatabase)
```

- **Entity (Task):** define la tabla en SQLite.
- **DAO (TaskDao):** contiene las operaciones de consulta e inserción.
- **Database (TaskDatabase):** configura Room con patrón Singleton.
- **Repository (TaskRepository):** centraliza el acceso a los datos.
- **ViewModel (TaskViewModel):** expone el estado a la UI y maneja la lógica.
- **UI (Compose):** observa el estado y se actualiza automáticamente.

## Implementación de Room

**Entity:**
```kotlin
@Entity(tableName = "tasks")
data class Task(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val title: String,
    val description: String = "",
    val completed: Boolean = false
)
```

**DAO:**
```kotlin
@Dao
interface TaskDao {
    @Query("SELECT * FROM tasks ORDER BY id DESC")
    fun getAllTasks(): Flow<List<Task>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertTask(task: Task)

    @Update
    suspend fun updateTask(task: Task)

    @Delete
    suspend fun deleteTask(task: Task)
}
```

`getAllTasks()` devuelve un `Flow`, por lo que cualquier cambio en la base de datos se refleja automáticamente en la UI. Las operaciones de escritura son `suspend` porque se ejecutan en una coroutine.

**Database:**
```kotlin
@Database(entities = [Task::class], version = 1, exportSchema = false)
abstract class TaskDatabase : RoomDatabase() {
    abstract fun taskDao(): TaskDao

    companion object {
        @Volatile private var INSTANCE: TaskDatabase? = null

        fun getDatabase(context: Context): TaskDatabase {
            return INSTANCE ?: synchronized(this) {
                Room.databaseBuilder(
                    context.applicationContext,
                    TaskDatabase::class.java,
                    "task_database"
                ).build().also { INSTANCE = it }
            }
        }
    }
}
```

Se usa el patrón Singleton para mantener una única instancia de la base de datos en toda la aplicación.

## Implementación de Jetpack Compose

**Navegación:** en lugar de una librería externa, se usa una `sealed class` con una variable de estado:

```kotlin
sealed class Screen {
    object List : Screen()
    object Add : Screen()
    data class Edit(val taskId: Int) : Screen()
}
```

Al cambiar el valor de `screen`, Compose recompone automáticamente la pantalla correspondiente.

**Lista de tareas:** `TaskListScreen` observa el `StateFlow` con `collectAsState()` y muestra las tareas en un `LazyColumn`.

**Formulario:** `TaskFormScreen` se reutiliza tanto para agregar como para editar. Si `taskId` es `null`, crea una tarea nueva; si tiene valor, precarga los datos de la tarea existente.

**Tarjeta de tarea:** `TaskItem` muestra el título, descripción, un `Checkbox` para marcar como completada (con tachado de texto), y botones de editar y eliminar. Al eliminar se muestra un `AlertDialog` de confirmación.

**Flujo de datos:** cuando el usuario realiza una acción (agregar, editar, eliminar, completar), el ViewModel llama al Repository, que actualiza Room. Room emite la nueva lista a través del `Flow`, el `StateFlow` se actualiza, y Compose recompone la UI automáticamente.
