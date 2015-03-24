The Phonetic Analysis plugin integrates phonetic token filter analysis with elasticsearch.

In order to install the plugin, run the following command from your elasticsearch directory (note: you might need to prepend `sudo` depending on your os.): 

```
bin/plugin install elasticsearch/elasticsearch-analysis-phonetic/2.4.2
```

On ubuntu 12.04 and 14.04, the default directory is `/usr/share/elasticsearch`.

See https://github.com/elastic/elasticsearch-analysis-phonetic/blob/master/README.md for additional information.

Reminder: you need to restart elasticsearch after you install the plugin.