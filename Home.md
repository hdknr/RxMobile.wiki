Welcome to the RxMobile wiki!

# IObservable<T1>を IObservable<T2>に変換

- [Observable.Select](https://msdn.microsoft.com/en-us/library/hh244306(v=vs.103).aspx)

~~~
using System.Reactive.Linq;

		public static IObservable<string> LoadXmlString(string base_url, string path){
			var url = base_url + path;
			var res = BlobCache.LocalMachine.GetOrFetchObject<string> (
				url, 
				() => Rest.GetString (base_url, path),
				DateTimeOffset.Now.AddHours (12));
			return res;
		}

		public static IObservable<XDocument> LoadXml(string base_url , string path){
			var str = LoadXmlString (base_url, path);
			return str.Select (s => XDocument.Parse (s));
		}
~~~

