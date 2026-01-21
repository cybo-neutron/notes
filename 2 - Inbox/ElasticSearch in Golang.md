---
noteID: 75db94ac-4734-40d5-9333-3065ab89b0e0
---
### Config setup
Installing Viper for loading the config
How will we be storing config of our application
- flags
- `.env` file
- `config.yml` file
.... and many more

We will look into how to load config from `.env` file

First install **viper**
```bash
go get github.com/spf13/viper
```

Setting up for reading config from `.env` file
```go
type Config struct {
	Env       string `env:"ENV" envDefault:"local"`
	UserIndex string `env:"USER_INDEX" envDefault:"users"`
	EsHost    string `env:"ES_HOST" envDefault:"http://localhost:9200"`
}

func LoadConfig() *Config {
	viper.SetConfigFile(".env")
	viper.SetConfigType("env")
	viper.AutomaticEnv()
	err := viper.ReadInConfig()
	if err != nil {
		if _, ok := err.(viper.ConfigFileNotFoundError); ok {
			log.Fatal("config file not found")
		}
		panic(err)
	}

	var config Config

	err = viper.Unmarshal(&config)
	if err != nil {
		log.Fatal("unable to decode into struct ", err)
	}

	return &config
}

```



## Setup elastic

```bash
go get github.com/elastic/go-elasticsearch/v9@latest
```


