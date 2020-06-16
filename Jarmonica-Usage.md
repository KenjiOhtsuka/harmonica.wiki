Jarmonica, migration with compiled Kotlin classes.
(In addition, [this page](https://improve-future.com/spring-boot-with-db-migration.html) may be helpful.)

## build.gradle

You have to add the following jar to buildscript classpath

* kotlin-script-util
* jdbc
* harmonica
* reflection

This tool can be retrieved from JCenter. So please add the repository, and dependency and apply plugin.

Example, using PostgreSQL

```gradle
buildscript {
    repositories {
        ...
        jcenter()
    }
    dependencies {
        classpath group: 'org.jetbrains.kotlin', name: 'kotlin-script-util', version: '1.3.20'
        classpath 'com.improve_future:harmonica:1.1.17'
    }
}

apply plugin: 'jarmonica'

repositories {
    ...
    jcenter()
    maven { url "https://jitpack.io" }
}
dependencies {
    // this section is for IDE helping, such as Intellij IDEA
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk8"
    runtimeOnly 'org.postgresql:postgresql:42.2.5'
    implementation 'com.improve_future:harmonica:1.1.17'
    implementation group: 'org.reflections', name: 'reflections', version: '0.9.11'
}
```

For other tool such as maven, sbt, etc, look at [JitPack Page](https://jitpack.io/#KenjiOhtsuka/harmonica).

## Create Config File

Harmonica needs the following file structure

```
`- src
  `- main
    `- kotlin
      `- db
        |- config
        | |- Default.kt <- default configuration file
        | `- Custom.kt <- you can create own configuration file
        `- migration
```

As default, `db` package must be contain config and migration package,
but you can change it in `build.gradle` as follows.

```
extensions.extraProperties["migrationPackage"] =
        "com.example.db"
```

In this case, config files must be in package `com.example.db.config`,
and migration files must be in `com.example.db.migration`.

### Default.kt

This file must includes database configuration as below.

```kotlin
package db

import com.improve_future.harmonica.core.DbConfig
import com.improve_future.harmonica.core.Dbms

class Default : DbConfig({
    dbms = Dbms.PostgreSQL
    dbName = "harmonica_test"
    host = "127.0.0.1"
    user = "developer"
    password = "developer"
})
```

If you create another database configuration file, you can use multi databases.

## Create Migration file

Execute `jarmonicaCreate` task.

```
./gradlew jarmonicaCreate
```

Then, migration file will be created. The file name will be like `M20180624011127704_Migration.kt`.

You can pass the migration name as Gradle property value.

```
./gradlew jarmonicaCreate -PmigrationName=HelloWorld
```

In this case, the migration file will be like `M20180624011127704_HolloWorld.kt`.


### Sample Migration

```kotlin
package db

import com.improve_future.harmonica.core.AbstractMigration

class M20180624011127704_HolloWorld : AbstractMigration() {
    override fun up() {
        createTable("sample_table") {
            integer("column_1")
            varchar("column_2")
            bool("column_3")
        }
    }

    override fun down() {
        dropTable("sample_table")
    }
}
```

After editing the migration file, you can migrate with command `./gradlew jarmonicaUp`.
Migration file must be object declaration inheriting `AbstractMigration`.

[Exposed](https://github.com/JetBrains/Exposed) can be used, too.

```kotlin
import org.jetbrains.exposed.sql.SchemaUtils.drop
import org.jetbrains.exposed.sql.SchemaUtils.create
import org.jetbrains.exposed.sql.Table

object Cities : Table() {
    val id = integer("id").autoIncrement().primaryKey() // Column<Int>
}

class M20180624011127704_HolloWorld : AbstractMigration() {
    override fun up() {
        create(Cities)
    }

    override fun down() {
        drop(Cities)
    }
}

```

## Command

* `jarmonicaUp`: migrate
    * `./gradlew jarmonicaUp`: migrate up all the migrations
    * `./gradlew jarmonicaUp -Pstep=N`: migrate up _N_ migrations
    * `./gradlew jarmonicaUp -Penv=Develop`: migrate using the configuration object, `Develop` instead of `Default`
    * `./gradlew jarmonicaUp -Psql`: show SQL (from 1.1.21)
    * `./gradlew jarmonicaUp -Psql=review`: only show SQL, doesn't migrate actually (from 1.1.21)
* `jarmonicaDown`: migrate down
    * `./gradlew jarmonicaDown`: migrate down 1 migration
    * `./gradlew jarmonicaDown -Pstep=N`: migrate down *N* migrations
    * `./gradlew jarmonicaDown -Penv=Develop`: migrate down using the configuration object, `Develop` instead of `Default`
    * `./gradlew jarmonicaDown -Psql`: show SQL (from 1.1.21)
    * `./gradlew jarmonicaDown -Psql=review`: only show SQL, doesn't migrate actually (from 1.1.22)
* `jarmonicaCreate`: create migration file
    * `./gradlew jarmonicaCreate`: create migration file `Migration_XXXXXXXXX`
    * `./gradlew jarmonicaCreate -PmigrationName=Abcdefg`: create migration file `Abcdefg_XXXXXXXX`
* `jarmonicaVersion`: print current migration version
    * `./gradlew jarmonicaVersion`: print current migration version

## Caution

Sometimes, it says "The connection has already been closed" and the migrations fail.
Then, execute `gradlew --stop` to clear dead connections.
